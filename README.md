# Proyecto_Final_Termodinamica.
import tkinter as tk
from tkinter import ttk, messagebox
import numpy as np
import matplotlib.pyplot as plt

from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
from CoolProp.CoolProp import PropsSI

# ============================================================
#        CLASE PRINCIPAL DEL SIMULADOR ORC
# ============================================================

class ORCTurbineGUI:
    def _init_(self, master):
        self.master = master
        master.title("Simulador de Turbina ORC – Versión Mamalona")

        # --------- FRAMES PRINCIPALES ----------
        self.input_frame = ttk.LabelFrame(master, text="Datos de entrada")
        self.input_frame.grid(row=0, column=0, padx=10, pady=10, sticky="nsew")

        self.result_frame = ttk.LabelFrame(master, text="Resultados")
        self.result_frame.grid(row=1, column=0, padx=10, pady=10, sticky="nsew")

        self.plot_frame = ttk.LabelFrame(master, text="Diagrama T–s")
        self.plot_frame.grid(row=0, column=1, rowspan=2, padx=10, pady=10, sticky="nsew")

        master.columnconfigure(1, weight=1)
        master.rowconfigure(1, weight=1)

        # --------- FLUIDO -----------
        ttk.Label(self.input_frame, text="Fluido de trabajo (ORC):").grid(row=0, column=0, sticky="w")
        self.fluido_var = ttk.Combobox(
            self.input_frame,
            values=["R245fa", "R1233zd(E)", "R134a"],
            state="readonly"
        )
        self.fluido_var.grid(row=0, column=1, padx=5, pady=5)
        self.fluido_var.current(0)

        # --------- ENTRADAS NUMÉRICAS -----------
        # Etiquetas
        labels = [
            "Presión de entrada P1 (MPa):",
            "Temperatura de entrada T1 (°C):",
            "Presión de salida P2 (kPa):",
            "Eficiencia isentrópica ηₜ (0–1):",
            "Gasto másico ṁ (kg/s):"
        ]

        # Valores por defecto mamalones (típicos de ORC)
        defaults = ["2.5", "140", "300", "0.85", "5.0"]

        self.entries = []
        for i, (txt, val) in enumerate(zip(labels, defaults), start=1):
            ttk.Label(self.input_frame, text=txt).grid(row=i, column=0, sticky="w")
            e = ttk.Entry(self.input_frame)
            e.insert(0, val)
            e.grid(row=i, column=1, padx=5, pady=3)
            self.entries.append(e)

        self.entry_P1, self.entry_T1, self.entry_P2, self.entry_eta, self.entry_m = self.entries

        # --------- BOTÓN CALCULAR ----------
        self.calc_button = ttk.Button(self.input_frame, text="Calcular turbina", command=self.calcular_turbina)
        self.calc_button.grid(row=6, column=0, columnspan=2, pady=10)

        # --------- CUADRO DE RESULTADOS ----------
        self.result_text = tk.Text(self.result_frame, width=55, height=12, state="disabled")
        self.result_text.grid(row=0, column=0, padx=5, pady=5)

        # --------- FIGURA MATPLOTLIB ----------
        self.fig, self.ax = plt.subplots(figsize=(6, 5))
        self.canvas = FigureCanvasTkAgg(self.fig, master=self.plot_frame)
        self.canvas.get_tk_widget().grid(row=0, column=0, padx=5, pady=5)

    # ============================================================
    #     FUNCIÓN PRINCIPAL DE CÁLCULO
    # ============================================================
    def calcular_turbina(self):
        try:
            fluido = self.fluido_var.get()

            # Conversión de unidades de entrada
            P1 = float(self.entry_P1.get()) * 1e6      # MPa → Pa
            T1 = float(self.entry_T1.get()) + 273.15   # °C → K
            P2 = float(self.entry_P2.get()) * 1000     # kPa → Pa
            eta = float(self.entry_eta.get())          # Eficiencia
            m = float(self.entry_m.get())              # kg/s

            # ---------------- VALIDACIONES BÁSICAS ----------------
            if P1 <= 0 or P2 <= 0:
                messagebox.showerror("Error", "Las presiones deben ser mayores que cero.")
                return

            if P2 >= P1:
                messagebox.showerror("Error", "P2 debe ser menor que P1 para que la turbina genere potencia.")
                return

            if eta <= 0 or eta > 1:
                messagebox.showerror("Error", "La eficiencia isentrópica debe estar entre 0 y 1.")
                return

            if m <= 0:
                messagebox.showerror("Error", "El gasto másico debe ser mayor que cero.")
                return

            # ---------------- ESTADO 1 (ENTRADA) ----------------
            # h1 y s1 en base a P1 y T1
            h1 = PropsSI("H", "P", P1, "T", T1, fluido)      # J/kg
            s1 = PropsSI("S", "P", P1, "T", T1, fluido)      # J/kg·K

            # Validar que sea vapor saturado o sobrecalentado
            Tsat1 = PropsSI("T", "P", P1, "Q", 1, fluido)    # Temperatura de saturación a P1
            if T1 < Tsat1:
                messagebox.showerror(
                    "Estado no válido",
                    "El estado de entrada está por debajo de la temperatura de saturación.\n"
                    "Debe ser vapor saturado o sobrecalentado."
                )
                return

            # ---------------- ESTADO 2s (ISENTRÓPICO) ----------------
            # s2s = s1, se busca h2s a P2
            h2s = PropsSI("H", "P", P2, "S", s1, fluido)

            # ---------------- ESTADO 2 REAL ----------------
            # Modelo de eficiencia isentrópica de turbina:
            #   η_t = (h1 - h2_real) / (h1 - h2s)
            # → h2_real = h1 - η_t (h1 - h2s)
            h2 = h1 - eta * (h1 - h2s)

            # Potencia
            Wdot = m * (h1 - h2) / 1000.0   # kW

            # Intento de calcular calidad de salida (si aplica)
            Q2_txt = "no aplica (fluido sobrecalentado o fuera de campana)"
            try:
                Q2 = PropsSI("Q", "P", P2, "H", h2, fluido)
                if 0.0 <= Q2 <= 1.0:
                    Q2_txt = f"{Q2*100:.2f} %"
            except Exception:
                pass

            # ---------------- MOSTRAR RESULTADOS ----------------
            self.mostrar_resultados(
                fluido=fluido,
                P1=P1, T1=T1, P2=P2,
                h1=h1, s1=s1, h2s=h2s, h2=h2,
                eta=eta, m=m, Wdot=Wdot, Q2_txt=Q2_txt
            )

            # ---------------- GRAFICAR T–s ----------------
            self.graficar_ts(fluido, s1, h1, h2s, h2, P1, P2)

        except ValueError:
            messagebox.showerror("Error", "Revisa que todos los datos numéricos estén bien escritos.")
        except Exception as e:
            messagebox.showerror("Error inesperado", f"Ocurrió un problema:\n{str(e)}")

    # ============================================================
    #     MOSTRAR RESULTADOS EN EL TEXTBOX
    # ============================================================
    def mostrar_resultados(self, fluido, P1, T1, P2, h1, s1, h2s, h2, eta, m, Wdot, Q2_txt):
        # Conversión a unidades más amigables
        P1_MPa = P1 / 1e6
        P2_kPa = P2 / 1e3
        T1_C = T1 - 273.15

        h1_kJ = h1 / 1000.0
        h2s_kJ = h2s / 1000.0
        h2_kJ = h2 / 1000.0

        s1_kJ = s1 / 1000.0

        self.result_text.config(state="normal")
        self.result_text.delete("1.0", tk.END)

        self.result_text.insert(tk.END, f"Fluido de trabajo: {fluido}\n")
        self.result_text.insert(tk.END, "-"*50 + "\n")
        self.result_text.insert(tk.END, "CONDICIONES DE ENTRADA:\n")
        self.result_text.insert(tk.END, f"P1 = {P1_MPa:.3f} MPa\n")
        self.result_text.insert(tk.END, f"T1 = {T1_C:.2f} °C\n")
        self.result_text.insert(tk.END, f"h1 = {h1_kJ:.2f} kJ/kg\n")
        self.result_text.insert(tk.END, f"s1 = {s1_kJ:.4f} kJ/kg·K\n\n")

        self.result_text.insert(tk.END, "CONDICIONES DE SALIDA:\n")
        self.result_text.insert(tk.END, f"P2 = {P2_kPa:.2f} kPa\n")
        self.result_text.insert(tk.END, f"h2s (isentrópico) = {h2s_kJ:.2f} kJ/kg\n")
        self.result_text.insert(tk.END, f"h2 (real) = {h2_kJ:.2f} kJ/kg\n")
        self.result_text.insert(tk.END, f"Eficiencia isentrópica ηₜ = {eta:.3f}\n")
        self.result_text.insert(tk.END, f"Calidad de vapor a la salida (aprox.) = {Q2_txt}\n\n")

        self.result_text.insert(tk.END, "DESEMPEÑO DE LA TURBINA:\n")
        self.result_text.insert(tk.END, f"Ṁ = {m:.3f} kg/s\n")
        self.result_text.insert(tk.END, f"Potencia generada ≈ {Wdot:.2f} kW\n")
        self.result_text.insert(tk.END, "-"*50 + "\n")
        self.result_text.insert(tk.END, "Nota: La potencia se calculó a partir de ṁ (h1 - h2).\n")

        self.result_text.config(state="disabled")

    # ============================================================
    #     GRÁFICO T–s (CAMPANA + ESTADOS + TRAYECTORIAS)
    # ============================================================
    def graficar_ts(self, fluido, s1, h1, h2s, h2, P1, P2):
        self.ax.clear()

        # --- Campana de saturación ---
        try:
            T_min = PropsSI("Tmin", fluido)
            T_crit = PropsSI("Tcrit", fluido)
            T_range = np.linspace(T_min + 1.0, T_crit - 1.0, 300)

            s_liq = [PropsSI("S", "T", T, "Q", 0, fluido) / 1000.0 for T in T_range]
            s_vap = [PropsSI("S", "T", T, "Q", 1, fluido) / 1000.0 for T in T_range]

            self.ax.plot(s_liq, T_range - 273.15, label="Líquido saturado")
            self.ax.plot(s_vap, T_range - 273.15, label="Vapor saturado")
        except Exception:
            pass  # Por si CoolProp falla con Tmin/Tcrit de algún fluido

        # --- Estados 1, 2s y 2 ---
        T1 = PropsSI("T", "H", h1, "P", P1, fluido)
        T2s = PropsSI("T", "H", h2s, "P", P2, fluido)
        T2 = PropsSI("T", "H", h2, "P", P2, fluido)

        s1_kJ = s1 / 1000.0
        s2s_kJ = PropsSI("S", "H", h2s, "P", P2, fluido) / 1000.0
        s2_kJ = PropsSI("S", "H", h2, "P", P2, fluido) / 1000.0

        # Puntos
        self.ax.scatter(s1_kJ, T1 - 273.15, color="blue", label="Entrada (1)")
        self.ax.scatter(s2s_kJ, T2s - 273.15, color="green", label="Salida isentrópica (2s)")
        self.ax.scatter(s2_kJ, T2 - 273.15, color="red", label="Salida real (2)")

        # Trayectoria teórica (isentrópica)
        self.ax.plot([s1_kJ, s2s_kJ], [T1 - 273.15, T2s - 273.15],
                     linestyle="--", color="green", label="Trayectoria isentrópica")

        # Trayectoria real
        self.ax.plot([s1_kJ, s2_kJ], [T1 - 273.15, T2 - 273.15],
                     linestyle="--", color="red", label="Trayectoria real")

        self.ax.set_xlabel("s [kJ/kg·K]")
        self.ax.set_ylabel("T [°C]")
        self.ax.set_title(f"Diagrama T–s para la turbina ORC ({fluido})")
        self.ax.grid(True)
        self.ax.legend(loc="best")

        self.fig.tight_layout()
        self.canvas.draw()


# ============================================================
#                  MAIN
# ============================================================
if _name_ == "_main_":
    root = tk.Tk()
    app = ORCTurbineGUI(root)
    root.mainloop()
