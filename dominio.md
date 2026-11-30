# REQUISITOS DEL PROGRAMA

Para facilidad de cálculos y evitar introducirse en temas legales se pedirá al usuario su sueldo líquido como
referencia para los cálculos a realizar.
Tanto los ingresos como los gastos deberán ser ingresados por los usuarios y la capacidad de ahorro 
será calculada mediante el programa.
El login es de un usuario personal de momento, no se descarta a futuro añadir la opción un usuario que contemple a una pareja.

# Objetivo del programa
El objetivo del programa es calcular la capacidad de ahorro del usuario ayudando a este a mejorar esta capacidad especialmente poniendo
atención en los gastos hormiga y las diferencias mensuales que tenga el usuario de este tipo de gastos  

# Al usuario se le pedirá:

- Ingresos: sueldo líquido, fecha de pago e ingresos extra generados al mes.
- Gastos fijos: arriendo, cuentas, internet, suscripciones, etc.
        Los gastos fijos se ingresan una vez y se pueden editar, agregar, quitar en el transcurso del tiempo

- Gastos variables: comida, locomoción, salidas, etc.
- Gastos anuales: Patentes, permnisos de circulación, seguros, etc
        Se ingresan una vez y pueden ser editados agregados o quitados en el transcurso del tiempo
- Gastos hormiga: café, antojos, delivery.

# ¿Qué calcula el programa?
Para cumplir el objetivo el cálculo a realizar es la resta del total de ingresos del usuario menos el total de gastos, el resultado de esta resta es la cantidad de ahorro que puede ahorrar el usuario ese mes en específico, con este resultado también se calculará el porcentaje en relación a sus ingresos totales para que el usuario vea de forma porcentual cual es su capacidad de ahorro.
Se hará hincapié al usuario en sus gastos hormiga una vez se le muestre su capacidad ahorrativa, se le mostrará en una sección aparte estos gastos por separado, en que gastó ese mes en específico y una comparación de cantidad y porcentual de gastos hormiga entre mes calculado y mes pasado.

# Fuera de alcance (por ahora)
- Cálculo de descuentos legales (AFP, salud, impuestos)
- Conexión directa con el banco
- Usuario de pareja (se evaluará a futuro)

# Preguntas abiertas
## Diseño del negocio
- Gastos anuales: ¿se cuentan completos el mes que se pagan o se dividen en 12 meses?
- Gastos fijos editables: si cambia el arriendo, ¿cómo evitamos que se alteren los meses pasados?
- Gastos hormiga: ¿los define el usuario con una categoría o por un monto máximo por gasto?
- Comparación con el mes pasado: ¿qué mostramos si el usuario no tiene datos del mes anterior?
- Gastos variables: ¿se registra cada gasto con fecha y monto, o solo el total por categoría?

## Técnicas
- Framework: ¿FastAPI?
- Base de datos: ¿SQLite al inicio y PostgreSQL al desplegar?
- Dinero: ¿guardar montos como enteros (pesos chilenos no tienen decimales)?
- ¿Qué tablas necesitamos y cómo se relacionan?
- ¿Tests desde el inicio? ¿Docker? ¿Dónde se despliega?