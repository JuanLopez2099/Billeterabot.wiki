## Requerimientos no funcionales

1. Los datos de cada usuario (gastos, ingresos, saldo) solo son accesibles por ese mismo usuario, sin excepción.

2. Las contraseñas se almacenan cifradas, nunca en texto plano.

3. El bot debe responder a un mensaje en menos de 5 segundos en condiciones normales.

4. La interfaz debe poder usarse sin necesidad de capacitación previa ni manual de usuario.

5. Las páginas del dashboard deben cargar su contenido principal en menos de 5 segundos en una conexión promedio.

6. La aplicación debe funcionar correctamente en los navegadores más usados (Chrome, Safari, Firefox).

7. El saldo disponible y los totales deben calcularse sin errores de redondeo en los montos.

8. El bot debe tolerar variaciones razonables al escribir montos (con o sin puntos, con o sin la palabra "pesos").

9. Los montos deben mostrarse siempre en formato de pesos colombianos (separador de miles, sin decimales).

10. Si el bot no logra guardar un movimiento por una falla temporal, debe notificar al usuario en vez de fallar en silencio.

11. La interfaz debe adaptarse correctamente a distintos tamaños de pantalla, incluyendo dispositivos intermedios como tablets, sin romper el diseño.

12. Las listas de gastos, ingresos y transferencias deben mantenerse fluidas (sin bloquear la interfaz) hasta con varios cientos de movimientos registrados.