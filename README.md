# Moviola

Moviola organiza, repasa y monta clips de juego en Windows, sin herramientas de pago.

Aquí solo se publican las versiones para descargar. El código vive en otro repositorio.

## Descargar

1. Ve a [Releases](../../releases/latest) y descarga `Moviola-win-x64.zip`.
2. Descomprímelo donde quieras y abre `Moviola.exe`. No hay instalador.

Una Moviola instalada desde aquí se actualiza sola cuando sale una versión nueva.

## Comprobar la descarga

Cada versión lleva `SHA256SUMS.txt`. En PowerShell:

```powershell
(Get-FileHash Moviola-win-x64.zip -Algorithm SHA256).Hash.ToLower()
```

El resultado tiene que coincidir con el de `SHA256SUMS.txt`.
