# Contexto de negocio — TP Churn de Clientes
**Semana 1 · Entendimiento del problema**

> Analista de retención en un e-commerce con 5.630 clientes activos. El año pasado se fue ~17% de la base. El gerente comercial pregunta: *"¿Podemos detectar qué clientes están por irse antes de que dejen de comprar? ¿Por qué nos dejan?"*

---

## 1. ¿Qué es churn y por qué le importa económicamente a la empresa?

Churn es la pérdida de clientes: alguien que compraba deja de hacerlo. En un e-commerce no hay contrato que se "cancele", así que el churn no es un evento explícito sino una **definición de comportamiento** que la empresa elige (por ejemplo: un cliente que no compra en los últimos N meses se considera "perdido"). Importa entenderlo desde el arranque: en este dataset el churn ya viene etiquetado en una columna binaria (1 = se fue, 0 = sigue activo), pero en la operación real *decidir qué cuenta como churn ya es media decisión de negocio*.

Por qué importa económicamente:

- **Erosiona ingresos recurrentes.** Cada cliente perdido es facturación futura que desaparece.
- **Destruye CLV (valor de vida del cliente).** Un cliente que se va temprano nunca llega a generar el margen acumulado que justificaba haberlo conseguido.
- **Obliga a reemplazar la base con adquisición, que es cara.** Para no decrecer hay que conseguir clientes nuevos al mismo ritmo que se van.

Dimensionado en este caso: 17% de churn anual sobre 5.630 clientes ≈ **957 clientes perdidos por año**. La empresa tiene que adquirir ~957 nuevos solo para quedar igual. Si pudiéramos anticipar y retener aunque sea una parte, el impacto en el resultado es directo.

Caso especialmente caro: el **churn temprano** (clientes nuevos que se van rápido). A ese cliente ya se le gastó en adquirirlo (CAC) y se va antes de amortizar esa inversión → pérdida neta.

---

## 2. ¿Qué significa que adquirir un cliente nuevo cuesta 5-7 veces más que retener uno?

Significa que conseguir un cliente nuevo —publicidad, descuentos de captación, onboarding— sale bastante más caro que las acciones para mantener contento a uno que ya tenés —buen servicio, beneficios de fidelización, una campaña de retención puntual—. La lógica de negocio: si retener es mucho más barato que adquirir, **gastar en evitar que un cliente se vaya rinde más que gastar en reemplazarlo después**.

**Aclaración honesta (importante para la defensa):** el "5-7x" es una **regla general del marketing** (popularizada por trabajos de Bain / Reichheld), no una ley ni un número medido en esta empresa. El múltiplo real depende del rubro, el canal y el producto. Si el gerente pregunta "¿de dónde sacaste el 5-7?", la respuesta correcta no es defender el número exacto, sino: *"es un rule of thumb del sector; lo que importa es que retener es claramente más barato que adquirir, y por eso anticipar el churn tiene buen retorno"*.

**Conexión con el TP:** este punto es lo que **justifica económicamente construir el modelo**. Si retener fuera igual de caro que adquirir, no valdría la pena el esfuerzo de predecir. Como no lo es, identificar con anticipación al 17% que se va permite intervenir con acciones de retención (baratas) y evitar el costo alto de reemplazo.

---

## 3. ¿Qué decisión concreta va a tomar el gerente comercial con tu análisis?

Esta es la pregunta que más importa: el modelo no es el entregable, **la acción comercial sí**. Lo que el modelo habilita:

- **A quién contactar.** En vez de hacer campañas de retención a toda la base (caro e ineficiente), el modelo da un score de riesgo y el gerente focaliza el esfuerzo en los clientes con alta probabilidad de irse.
- **Qué palanca mover, según el driver.** Si el riesgo se concentra en clientes con Tenure bajo → reforzar onboarding / primeros 90 días. Si pesa Complain → atención prioritaria a quienes reclamaron. Si pesa DaySinceLastOrder alto → campaña de reactivación.
- **Cómo repartir un presupuesto de retención limitado.** Asignar la plata donde más riesgo hay, en lugar de regarla a todos por igual.

**Punto clave a adelantar** (conecta el negocio con la métrica de la Semana 3): la decisión depende del balance entre **no perderse clientes que se van** (Recall) y **no malgastar incentivos en gente que igual se quedaba** (Precision). Cuál priorizar es una **decisión de negocio, no técnica**: ¿qué es peor para la empresa, perder un cliente o regalar un cupón de más? Eso lo define el gerente según el costo relativo de cada error; el rol del análisis es darle esa información clara para que decida.
