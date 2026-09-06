# pwrp-edge-tools

**Índice de descargas, no un repositorio de código.**

Existe para una sola cosa: publicar binarios como *release* para que un gateway
pueda descargarlos **cuando la VPN o el almacenamiento privado de artefactos no
están alcanzables**. No hay aquí ninguna intención de atender a nadie de fuera.

Por eso:

- **el código fuente no va aquí.** Cada binario se compila en su propio
  repositorio privado y sólo el artefacto se publica;
- **los binarios no se commitean**, se adjuntan a un *release*;
- **la descripción de un release es una línea**: qué es y para qué arquitectura.
  Ni relatos de incidentes, ni nombres de clientes, ni rutas de API internas.
  Esto es público.

Ningún binario lleva credenciales dentro. Los endpoints y los secretos viven en
ficheros de configuración del gateway.

## Releases

| release | qué es | fuente |
|---|---|---|
| `edge-gec-v1.3.0` | lector de medidores de frontera, `pwrp-edge-gec`, Linux x86-64 | `pwrp-edge-gec` |
| `gec-neta-v0.1.2` | predecesor del anterior, `gec-neta`, Linux x86-64 | `pwrp-edge-gec` |
| `pwrp-xm-ftpsync-v2.0.0` | sincronización FTP con XM, .NET 10 | `pwrp-edge-tools`* |
| `pwrp-edge-mqtt2http-net10-v2` | puente MQTT a HTTP para sitios sin WireGuard | `pwrp-edge-tools`* |
| `pwrp-edge-dlms-v0.1.2` | cliente de diagnóstico DLMS | `pwrp-edge-dlms` |
| `iec104-v2.0.0` | cliente de diagnóstico IEC 60870-5-104 | `pwrp-edge-iec104` |

\* pendiente de localizar su repositorio de origen.

## Cómo descarga un gateway

    curl -fsSL -o <binario> \
      https://github.com/powerpco/pwrp-edge-tools/releases/download/<tag>/<binario>

Los *releases* no se borran ni se re-etiquetan: un gateway puede estar apuntando
a cualquiera de ellos.
