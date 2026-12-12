DATASET SINTETICO PARA PRACTICAR DATABRICKS

Archivos CSV UTF-8 con encabezados. Todos los datos son ficticios.
customers: 200 clientes; products: 50 productos; orders: 1000 pedidos; order_items: detalle; payments: pagos.
Relaciones: orders.customer_id -> customers.customer_id; order_items.order_id -> orders.order_id; order_items.product_id -> products.product_id; payments.order_id -> orders.order_id.
Ejercicios: ingesta Bronze, casteo y deduplicacion Silver, joins, agregaciones Gold, particion por file_date, ventas por pais/categoria, pedidos sin pagos, Delta MERGE, ventanas y control de calidad.
Nota: los importes de pagos son sinteticos y los estados cancelled/refunded permiten analizar devoluciones.
Ejemplo de lectura en Databricks tras subir los CSV a un Volume:
  df = spark.read.option("header", True).option("inferSchema", True).csv("/Volumes/<catalog>/<schema>/<volume>/orders.csv")
