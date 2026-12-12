# esphome-wmbus-esp8266

Anpassning av `wmbus`-komponenten från [SzczepanLeon/esphome-components](https://github.com/SzczepanLeon/esphome-components), tag **3.2.3**, så att den kompilerar på **ESP8266** med **ESPHome 2026.11**. Version 4.x och senare stöder inte ESP8266.

Ändringar mot 3.2.3 (se `wmbus-3.2.3-esphome2026.patch`):
- `std::map` i stället för `map` (krockar med Arduinos `map()`)
- egen `format_hex_pretty` (std::string-varianten är borttagen ur ESPHome)
- `cv.ipv4address` och `IPAddress::str_to`
- header-biblioteket [SzczepanLeon/wmbus-drivers](https://github.com/SzczepanLeon/wmbus-drivers) 1.3.13 är inbakat (ESPHome 2026 kräver library.json)

All kod tillhör ursprungsförfattarna. Det här är bara ett testbygge.

```yaml
external_components:
  - source: github://skarsjo/esphome-wmbus-esp8266@main
    components: [ wmbus ]
```
