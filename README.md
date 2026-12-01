# Calentamiento Graphtec → Excel

App web para los ensayos de calentamiento con el registrador Graphtec GL840. Lee los CSV del Graphtec, aplica la corrección de temperatura y genera un solo Excel con la hoja de resumen y una hoja por ensayo con su gráfica.

**Abrir la app:** https://take-ph.github.io/Calentamiento-graphtec/

Todo se procesa en el navegador: los CSV y los Excel no se suben a ningún servidor.

## Cómo se usa

1. **Elige el modo**
   - **Con corrección:** T corregida = T declarada (por defecto 40 ºC) + (T termopar − T ambiente).
   - **Sin corrección (single fault):** incremento ΔT = T termopar − T ambiente.
2. **Suelta los archivos:** los CSV tal cual salen del Graphtec y tu Excel de nombres.
   - **Nombres:** la app busca la columna «Nombre». Si el Excel también tiene una columna de canal («Termopar» o «CH»), asigna los nombres por canal; si no, por orden.
   - **Ambiente:** se detecta solo si un termopar se llama exactamente **«Ambiente exterior»**. Si no, hay que elegirlo antes de guardar.
   - **Nombre de cada ensayo:** el nombre del archivo CSV (por ejemplo «240-60 Hz») es el título de su columna en «datos» y el nombre de su hoja. Se puede cambiar.
3. **Revisa la tabla «datos»**
   - **Corregir un nombre:** escribe encima.
   - **Mover una fila:** arrastra ⋮⋮. Si arrastras un canal sin nombre (por ejemplo el CH64 que sustituye al CH1) sobre otra fila, se queda con su nombre y su sitio.
   - **Quitar una fila del Excel:** desmárcala.
4. **Pulsa «Guardar Excel»**
   - Primero la hoja «datos», desde E3, con las fórmulas, por ejemplo `=40+(G4-$G$48)`.
   - Después una hoja por CSV con la fecha y hora y los canales, y su gráfica.

## Seguir otro día

Suelta el Excel que guardaste junto con los CSV nuevos. La app recupera los nombres, el orden y los ensayos anteriores con sus curvas, y añade los nuevos. No edites a mano ese Excel si vas a seguir usándolo en la app.

## Opciones

- **Valor final:** el último valor (por defecto) o la media de los últimos N minutos.
- **Quitar lecturas de fallo:** activado por defecto. Quita las lecturas fuera de rango y los picos aislados de más de 15 ºC, y avisa de cuántos quita en cada canal.
- **Datos en cada hoja:** todos o 1 de cada 5, 10 o 60, para ensayos muy largos o con muchos canales. El valor final siempre se calcula con todos los datos.
