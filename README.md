# 3147253--Velasquez-Paulina-FastAPI-Semana05

## ¿  QUE HICIMOS ?
Creamos un **mini sistema de posts** en el cual los usuarios, al iniciar sesión correctamente, podían crear publicaciones.  
También revisamos que algunos endpoints estuvieran protegidos y que solo los usuarios con rol adecuado pudieran acceder.

## Resultados obtenidos
❌ Acceso sin token → error 401 ✅ (se cumple, no deja entrar sin autenticación)
❌ Token inválido → error 401 ✅ (se cumple, detecta el token falso)
❌ Usuario sin permisos → error 403 ✅ (se cumple, diferencia roles y niega acceso)
✅ Token válido → acceso exitoso ✅ (se cumple, permite a usuarios autenticados con rol adecuado usar el sistema

## REFLEXION
Esta práctica nos permitió comprender la importancia proteger correctamente los endpoints de una API, usar **tokens JWT** para un sistema de autenticación y Manejar **roles de usuario** para autorización.
