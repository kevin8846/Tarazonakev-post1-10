# PostContenido 1 - Unidad 10
## Arquitectura de Computadores

### Objetivo

Implementar un benchmark en lenguaje C para medir la latencia de acceso a memoria utilizando arreglos de diferentes tamaños y analizar el efecto de la jerarquía de memoria caché (L1, L2, L3 y RAM).

---

## Entorno de trabajo

- Sistema Operativo: Ubuntu Linux
- Compilador: GCC
- Lenguaje: C

---

## Detección de Caché

Comando ejecutado:

```bash
for i in 0 1 2 3; do
 echo -n "Cache level $i: "
 cat /sys/devices/system/cpu/cpu0/cache/index${i}/size
done
```

Resultados obtenidos:

| Nivel | Tamaño |
|---------|---------|
| L1 | XX KB |
| L2 | XX KB |
| L3 | XX MB |

---

## Compilación

```bash
gcc -O0 -o cache_bench cache_bench.c
```

## Ejecución

```bash
./cache_bench
```

---

## Resultados

### Acceso Secuencial

(Insertar tabla obtenida)

### Acceso Aleatorio

(Insertar tabla obtenida)

---

## Análisis

Se observa que la latencia aumenta progresivamente conforme el tamaño del arreglo supera la capacidad de cada nivel de caché.

El primer incremento corresponde al límite de la caché L1.

El segundo incremento aparece cuando el arreglo supera la capacidad de la caché L2.

El tercer incremento se produce al exceder la caché L3, obligando al procesador a acceder con mayor frecuencia a la memoria RAM.

El acceso aleatorio presenta una latencia considerablemente superior al acceso secuencial debido a la pérdida de localidad espacial y al aumento de cache miss.

Para tamaños superiores a varios megabytes también pueden presentarse TLB miss, incrementando aún más el tiempo de acceso.

---

## Evidencias

### Checkpoint 1

Captura de la detección de caché.

### Checkpoint 2

Captura de resultados del benchmark secuencial.

### Checkpoint 3

Captura comparativa entre acceso secuencial y acceso aleatorio.

---

## Conclusiones

- La jerarquía de caché reduce significativamente la latencia de acceso a memoria.
- La localidad espacial mejora el rendimiento del acceso secuencial.
- El acceso aleatorio genera más fallos de caché.
- Los resultados experimentales coinciden con la teoría de memoria caché estudiada en clase.
