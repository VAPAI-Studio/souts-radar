# SOUTS Radar

Dashboard público de oportunidades audiovisuales. HTML/CSS/JavaScript estáticos, sin dependencias de ejecución ni backend expuesto.

`data.json` es una proyección explícita de campos públicos del registro de investigación de SOUTS: llamados, evaluaciones orientativas y estado de cobertura. No contiene base SQLite, tokens, mensajes, memorias ni credenciales. Los textos de terceros se resumen y se enlaza a la fuente; no se redistribuyen pliegos.

La Raspberry ejecuta las búsquedas en Hermes y publica automáticamente snapshots cuando cambia el registro. El navegador busca una actualización cada 60 segundos. La disponibilidad depende de las búsquedas, sincronización, publicación de Pages y caché; la fecha de última búsqueda siempre queda visible.

Los estados pendientes/bloqueados no tienen puntaje. Los ejemplos ficticios de propuestas no se incluyen en el registro. La posición competitiva no es una probabilidad estadística de adjudicación. Verificar pliegos, elegibilidad y vigencia antes de decidir presentar oferta.

Publicación pública autorizada por el usuario de SOUTS; no agregar documentos internos, ofertas privadas o información comercial confidencial al exportador.
