# AutoClaro US — Public MCP Server & OpenAPI (Spanish US Auto Tools)

Free, no-auth **Model Context Protocol (MCP)** remote server and **OpenAPI 3.1** specification powered by **[AutoClaro US](https://autoclarous.com)** — built for Spanish-speaking used car buyers and owners in the United States (TX, CA, FL, IL, AZ, NY and all 50 states + DC).

- **Remote MCP Endpoint (Streamable HTTP / JSON-RPC 2.0):** `https://autoclarous.com/api/public/mcp`
- **MCP Discovery Manifest:** `https://autoclarous.com/.well-known/mcp.json`
- **OpenAPI 3.1 Spec (ChatGPT Custom Actions):** `https://autoclarous.com/api/public/openapi.json`
- **LLMs Index:** `https://autoclarous.com/llms.txt` · `https://autoclarous.com/llms-full.txt`
- **Open 50-State DMV Dataset (JSON + Table):** `https://autoclarous.com/es/datos`

---

## Available MCP Tools (7)

| Tool | Description | Web Resource |
| :--- | :--- | :--- |
| `checar_vin_gratis` | Decodes any 17-char US VIN via NHTSA + lists open safety recalls and returns a shareable verification card URL (`/v/[vin]`). | [Free VIN & Plate Lookup](https://autoclarous.com/) |
| `calcular_dmv_estado` | Estimates Sales Tax, title/registration fees, and Smog Check costs across all 50 US states + DC. | [50-State DMV Calculator](https://autoclarous.com/es/calculadoras/dmv) |
| `verificar_reglas_smog_estado` | Checks general state Smog Check / emissions requirements by state, model year, and EV status. | [DMV & Smog Open Data](https://autoclarous.com/es/datos) |
| `consultar_codigo_obd2` | Spanish diagnostics, US repair cost ranges (USD), and Smog Check pass/fail verdict for top 40 OBD-II Check Engine codes (`P0420`, `P0300`, `P0171`, etc.). | [OBD-II Code Catalog](https://autoclarous.com/es/codigos-check-engine) |
| `solicitar_cotizacion_seguro_es` | Captures a Spanish auto insurance quote request directly from chat (`readOnlyHint: false`). | [Seguros en Español](https://autoclarous.com/es/seguros) |
| `consultar_transmision_y_talleres` | Diagnoses CVT/DSG/automatic transmission symptoms & US repair cost ranges (`readOnlyHint: true`). | [Transmisiones](https://autoclarous.com/es/transmisiones) |
| `solicitar_diagnostico_transmision` | Submits a Spanish transmission diagnostic request from chat (`readOnlyHint: false`). | [Transmisiones](https://autoclarous.com/es/transmisiones) |

---

## Quick Connect (Claude Desktop / Cursor / Windsurf)

Add this to your MCP client configuration:

```json
{
  "mcpServers": {
    "autoclaro-us": {
      "url": "https://autoclarous.com/api/public/mcp"
    }
  }
}
```

## Example `curl` Requests

### 1. MCP JSON-RPC 2.0 (`tools/call`)
```bash
curl -X POST https://autoclarous.com/api/public/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"calcular_dmv_estado","arguments":{"state_code":"FL","price_usd":10000}}}'
```

### 2. REST Quick Queries (OpenAPI / ChatGPT Actions)
```bash
# Decode VIN & NHTSA recalls
curl "https://autoclarous.com/api/public/mcp?tool=vin&vin=1HGCV1F30JA012345"

# Calculate Texas DMV tax & plates on a $12,000 car
curl "https://autoclarous.com/api/public/mcp?tool=dmv&state=TX&price=12000"

# Check OBD-II code P0420 (cost & Smog Check verdict)
curl "https://autoclarous.com/api/public/mcp?tool=obd2&code=P0420"

# Download full 50-state + DC DMV Dataset (JSON)
curl "https://autoclarous.com/api/public/mcp?format=dmv-dataset"
```

---

## Free Spanish Web Tools on AutoClaro US
- [Buscador Gratis de VIN y Placas (NHTSA)](https://autoclarous.com/)
- [Calculador de Costos DMV — 50 Estados + DC](https://autoclarous.com/es/calculadoras/dmv)
- [Generador Gratis de Contrato de Compra-Venta (Bill of Sale EN/ES)](https://autoclarous.com/es/herramientas/contrato-compra-venta-auto)
- [Checklist de Inspección en Cita + Calculador de Regateo](https://autoclarous.com/es/herramientas/checklist-inspeccion-regateo)
- [Verificador Uber, Lyft, DoorDash y Smog Check](https://autoclarous.com/es/herramientas/verificador-uber-lyft-smog)
- [Calculadora ¿Arreglar o Vender Carro Chocado?](https://autoclarous.com/es/calculadoras/arreglar-o-vender-chocado)
- [Catálogo de Fallas Comunes, Recalls y Años a Evitar](https://autoclarous.com/es/problemas)
- [Comparador y 30 Duelos de Carros Usados (X vs Y)](https://autoclarous.com/es/comparar-modelos)
- [Guías de Seguros en Español (CA AB 60, TX Matrícula Consular, FL PIP/PDL)](https://autoclarous.com/es/seguros)
- [Préstamos de Carro con ITIN](https://autoclarous.com/es/prestamos/con-itin)

---

## License & Contact
MIT License · Website: https://autoclarous.com · Contact: `hola@autoclarous.com`
