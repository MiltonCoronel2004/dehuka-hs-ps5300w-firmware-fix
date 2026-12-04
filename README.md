# Mando Dehuka HS-PS5300W que no responde: cómo lo arreglé

> Reparado y verificado **en PC y PS5, detectado como DualSense** (4 de diciembre de 2026, Windows 11).
> Es un solo caso. No es un procedimiento oficial de Dehuka ni de Honson.

## El problema

El mando era nuevo y:

- Se identificaba como **DualShock 4** aunque se vende para PS5.
- Tenía **flecha abajo y L3 apretados solos** según la PC, aunque físicamente estaba correcto.
- La mayoría de los botones no respondía o marcaba otra cosa. M2 enviaba el equivalente a la acción del botón Share de PlayStation 5, M1 no respondía y el botón PS/Home (ícono de casa) funcionaba. Los sticks y gatillos solo eran detectados por la PC.

## La causa

**Estaba mal lo grabado en la memoria del mando** (firmware o su configuración). No eran los botones: al reescribirla, volvieron a funcionar todos.

Qué parte exacta estaba mal no lo sé, porque no pude copiar el contenido anterior.

## ¿Por qué ahora se detecta bien?

No fue cambiar un "firmware de PS4" por uno de PS5: el mando ya tenía una versión de la línea PS5 (`0x13`), y otro con ese chip y versión se identificaba como DualSense. Al actualizar se **reescribió toda la memoria** (programa y configuración), y eso eliminó lo que hacía que este se presentara como DualShock 4 (`054C:09CC`).

Ahora se presenta como DualSense (`054C:0CE6`) y lee bien sus botones. La causa exacta no la conozco.

## Quién es Honson

Un fabricante que produce mandos para otras marcas y publica actualizadores en su web. Su modelo **HS-PS5300W** tiene el mismo código y diseño que el Dehuka, así que **probablemente es el fabricante original**.

Dehuka es la marca que lo vende.

## El camino directo a la solución

1. **Probé un botón por vez** mirando los datos USB: confirmé qué fallaba.
2. **Consulté qué chip tiene el mando**, con un comando extraído del actualizador de Honson (solo consulta). Contestó `ZPV01011`, versión `0x13`.
3. **Comparé con los registros del actualizador:** otro mando con ese chip y esa versión se había identificado como DualSense y se actualizó a la V14.
4. **Descubrí por qué el actualizador no servía:** buscaba ese chip solo como DualSense, y el mío aparecía como DualShock 4.
5. **Modifiqué esa búsqueda** en una copia (14 celdas de una tabla).
6. **Actualicé** a la V14.

**No sirvió:** el botón Reset, los ajustes de la PS5, otros puertos USB ni encender con botones apretados.

Y ojo: llegué a creer que era una falla física y estaba equivocado.

## Antes de intentarlo

- **No hay vuelta atrás y el mando puede quedar muerto.** Probablemente pierdas la garantía. Si tenés la posibilidad de solicitar un cambio o reembolso, consideralo antes de modificar el firmware. De cualquier manera, queda bajo total decisión de la persona que haga esto.
- Solo si tu mando es `054C:09CC` **y** el chip responde `ZPV01011`. Si no, **no recomiendo seguir**. No me hago cargo de los resultados negativos.
- No arregla fallas físicas.
- El actualizador no está firmado, corre como administrador e instala un controlador.

## Pasos

1. Desconectá cualquier otro mando de PlayStation.
2. **Comprobá el chip** con `consultar_chip.py` (abajo). Necesita Python 3.
3. **Descargá el actualizador** desde Honson:
   [página](https://www.honsonstore.com/only-accept-oem-order-ps5-wired-controller-p6136.html) · [paquete V14](https://www.honsonstore.com/u_file/2509/file/87554591ac.rar)

   SHA-256 del que utilicé: `BAA0C5754EC8E909E1A6CCCAFAB6B957138B3B632AF0A3097B75107E713CD7FC`

4. Extraelo y, sobre una copia, **ejecutá `parchear_tabla.ps1`** (abajo; necesita Excel):

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\parchear_tabla.ps1 -Carpeta ".\P5300 Wired Gamepad Updater\DATA\DATA"
   ```

   Tiene que decir **14 filas**.

5. Con **solo ese mando conectado**, abrí `MP Mode.exe`, aceptá el permiso y pulsá **START**.
6. **No desconectes ni cierres nada** hasta ver el tilde. En mi caso reapareció como DualSense en menos de 30 segundos; puede parecer apagado.
7. Probalo en [hardwaretester.com/gamepad](https://hardwaretester.com/gamepad).

**No vuelvas a ejecutar el actualizador**, y nunca con un DualSense original conectado.

El video de Honson pide desactivar el antivirus: no lo recomiendo. Desconozco si alguno lo bloquea.

## Resultado

| | Antes | Después |
|---|---|---|
| Identificación | DualShock 4 | DualSense |
| Entradas trabadas | Sí | No |
| Botones, flechas, gatillos | Casi todos fallaban | Todos responden en PC |
| Táctil y sensor de movimiento | No | Sí |
| Funcionamiento en PS5 | No | Sí |

Verifiqué su funcionamiento en PS5 jugando GTA VI. Queda pendiente un problema de comportamiento con L2 en la consola que no pude reproducir en PC donde se presiona a veces L2 varias veces por si solo, o actua como esto casuando que el jguador apunte y desapunte por unos instantes. Si alguien lo soluciona por favor aportar información, si yo lo hago, actualizaré.

**Sin probar:** vibración completa (vibró en pocos casos y no estoy seguro), altavoz, y Turbo. Si la consola ofrece actualizar el control, por precaución no aceptes, no esta probado.

**Probado:** Vibración parcial, auriculares, funcionamiento general y compatibilidad con PS5.

---

<details>
<summary><b>consultar_chip.py</b> (solo consulta, no graba)</summary>

Versión resumida de los programas que utilicé; no la volví a probar contra un mando sin reparar.

La salida esperada es `Chip: ZPV01011`.

```python
"""Pregunta chip y versión a un mando 054C:09CC. Windows, Python 3, sin librerías externas."""
import ctypes as c
import re
import sys
from ctypes import wintypes as w

k32 = c.WinDLL("kernel32", use_last_error=True)
hid = c.WinDLL("hid", use_last_error=True)
setup = c.WinDLL("setupapi", use_last_error=True)


class GUID(c.Structure):
    _fields_ = [("a", w.DWORD), ("b", w.WORD), ("c", w.WORD), ("d", c.c_ubyte * 8)]


class IFDATA(c.Structure):
    _fields_ = [("cbSize", w.DWORD), ("guid", GUID), ("flags", w.DWORD), ("reserved", c.c_void_p)]


setup.SetupDiGetClassDevsW.restype = c.c_void_p
setup.SetupDiGetClassDevsW.argtypes = [c.c_void_p, w.LPCWSTR, w.HWND, w.DWORD]
setup.SetupDiEnumDeviceInterfaces.argtypes = [c.c_void_p, c.c_void_p, c.c_void_p, w.DWORD, c.c_void_p]
setup.SetupDiGetDeviceInterfaceDetailW.argtypes = [c.c_void_p, c.c_void_p, c.c_void_p, w.DWORD,
                                                   c.c_void_p, c.c_void_p]
k32.CreateFileW.restype = w.HANDLE
k32.CreateFileW.argtypes = [w.LPCWSTR, w.DWORD, w.DWORD, c.c_void_p, w.DWORD, w.DWORD, w.HANDLE]
k32.ReadFile.argtypes = [w.HANDLE, c.c_void_p, w.DWORD, c.c_void_p, c.c_void_p]
k32.WriteFile.argtypes = [w.HANDLE, c.c_void_p, w.DWORD, c.c_void_p, c.c_void_p]


def rutas_hid():
    guid = GUID()
    hid.HidD_GetHidGuid(c.byref(guid))
    info = setup.SetupDiGetClassDevsW(c.byref(guid), None, None, 0x12)
    i = 0
    while True:
        d = IFDATA()
        d.cbSize = c.sizeof(IFDATA)
        if not setup.SetupDiEnumDeviceInterfaces(info, None, c.byref(guid), i, c.byref(d)):
            return
        n = w.DWORD()
        setup.SetupDiGetDeviceInterfaceDetailW(info, c.byref(d), None, 0, c.byref(n), None)
        buf = c.create_string_buffer(n.value)
        c.cast(buf, c.POINTER(w.DWORD))[0] = 8 if c.sizeof(c.c_void_p) == 8 else 6
        if setup.SetupDiGetDeviceInterfaceDetailW(info, c.byref(d), buf, n.value, None, None):
            yield c.wstring_at(c.addressof(buf) + 4)
        i += 1


def leer(h):
    buf = c.create_string_buffer(64)
    n = w.DWORD()
    if not k32.ReadFile(h, buf, 64, c.byref(n), None):
        raise c.WinError(c.get_last_error())
    return buf.raw[:n.value]


def main():
    mandos = [p for p in rutas_hid() if re.search(r"vid_054c&pid_(05c4|09cc|0ce6)", p, re.I)]
    if len(mandos) != 1 or "pid_09cc" not in mandos[0].lower():
        sys.exit(f"Tiene que haber un solo mando de este tipo y ser 054C:09CC. Detectados: {mandos}")
    h = k32.CreateFileW(mandos[0], 0xC0000000, 3, None, 3, 0, None)
    if h == w.HANDLE(-1).value:
        raise c.WinError(c.get_last_error())
    paquete = c.create_string_buffer(32)
    paquete[0], paquete[1], paquete[2] = 0x05, 0xD1, 0xA6   # informe 5, consulta de versión
    n = w.DWORD()
    if not k32.WriteFile(h, paquete, 32, c.byref(n), None):
        raise c.WinError(c.get_last_error())
    for _ in range(300):
        r = leer(h)
        k = r.find(b"ZP")
        if k >= 0 and len(r) > k + 10:
            print("Chip:", r[k:k + 8].decode("ascii", "replace"), " Versión: 0x%02x" % r[k + 10])
            return
    print("No contestó con un identificador ZP. No seguir con este procedimiento.")


if __name__ == "__main__":
    main()
```
</details>

<details>
<summary><b>parchear_tabla.ps1</b> (modifica la copia del actualizador)</summary>

```powershell
param([Parameter(Mandatory)][string]$Carpeta)   # la carpeta ...\DATA\DATA
$ErrorActionPreference = 'Stop'
$dll  = Join-Path (Resolve-Path -LiteralPath $Carpeta) 'List.dll'
$orig = "$dll.original"
if (-not (Test-Path -LiteralPath $orig)) { Copy-Item -LiteralPath $dll -Destination $orig }

$tmp = Join-Path $env:TEMP ('tabla_' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory $tmp | Out-Null
Copy-Item -LiteralPath $orig -Destination "$tmp\in.xls"

$xl = New-Object -ComObject Excel.Application
$xl.Visible = $false; $xl.DisplayAlerts = $false; $xl.AutomationSecurity = 3
try {
    $wb = $xl.Workbooks.Open("$tmp\in.xls")
    $hoja = $wb.Worksheets.Item(1)
    $n = 0
    for ($f = 2; $f -le $hoja.UsedRange.Rows.Count; $f++) {
        # columna B = chip, columna C = PID1
        if ($hoja.Cells.Item($f, 2).Text -eq 'ZPV01011' -and $hoja.Cells.Item($f, 3).Text -eq '0CE6') {
            $hoja.Cells.Item($f, 3).NumberFormat = '@'
            $hoja.Cells.Item($f, 3).Value2 = '09CC'
            $n++
        }
    }
    $wb.SaveAs("$tmp\out.xls", 56)   # formato Excel 97-2003
    $wb.Close($false)
    "Filas cambiadas: $n (en el paquete V2 son 14)"
} finally {
    $xl.Quit()
}
Copy-Item -LiteralPath "$tmp\out.xls" -Destination $dll -Force
Remove-Item -LiteralPath $tmp -Recurse -Force
```
</details>

---

*No incluye archivos de los fabricantes. Quien lo siga lo hace bajo su responsabilidad.*
