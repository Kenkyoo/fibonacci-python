# Secuencia de Fibonacci con Python y CustomTkinter

Aplicación simple hecha para practicar Python. Muestra la secuencia de Fibonacci según el número ingresado por el usuario.

## 🖥️ Características

* GUI hecha con **CustomTkinter**.
* Entrada de un número entero.
* Muestra la secuencia completa hasta ese número.
* Validación de errores básicos.

## 🚀 Cómo usar

1. Ejecuta el archivo Python.
2. Escribe un número entero en el campo de texto.
3. Presiona **Mostrar**.
4. La app mostrará la secuencia de Fibonacci.

## 📦 Requisitos

```bash
pip install customtkinter
```

## 📚 Código principal

```python
import customtkinter as ctk

def calc():
    a, b = 0, 1
    n = entry.get()
    try:
        f = []
        num = int(n)
        for _ in range(num):
            a, b = b, a + b
            f.append(str(a))
        label_result.configure(text=f"Secuencia: {', '.join(f)}")
    except:
        label_result.configure(text="Solo números")

ctk.set_default_color_theme("dark-blue")
app = ctk.CTk()
app.title("Secuencia de Fibonacci ")
app.geometry("700x200")

label = ctk.CTkLabel(app, text="Ingresa un número entero para mostrar la secuencia de fibonacci en dicho rango", fg_color="transparent")
label.pack(padx=20, pady=10)

entry = ctk.CTkEntry(app, placeholder_text="Ingresa un número")
entry.pack(padx=20, pady=10)

btn = ctk.CTkButton(app, text="Mostrar", command=calc)
btn.pack(pady=10)

label_result = ctk.CTkLabel(app, text="Esperando...")
label_result.pack(pady=10)

app.mainloop()
```

## 📄 Licencia

Libre para usar y modificar.
