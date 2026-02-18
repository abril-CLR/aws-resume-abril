# AWS Resume Challenge - Log de Aprendizaje

**Participante:** Abril Chantire
**Fecha inicio:** 18 de febrero, 2026
**Deadline:** 21 de febrero, 2026

---

## Día 1 - Martes 18 de Febrero

### ✅ Completado

#### Fase 1: Website (Tiempo: ~30 min)
- **13:00-13:10** Creé repositorio en GitHub: `aws-resume-abril`
- **13:10-13:15** Subí mi CV en PDF al repositorio, cloné repo localmente
- **13:15-13:30** Creé estructura básica del website (index.html + style.css + challenge-log.md)
- **13:30** Push a GitHub exitoso

**Traba encontrada:** Credenciales de AWS - necesité solicitar acceso a cuenta Sandbox
**Solución:** Luis me dio acceso a la cuenta Sandbox (007242755187)

#### Fase 2: S3 (Tiempo: ~10 min) ✅
- **13:35-13:40** Creé S3 bucket: `abril-resume-website` en us-east-1
  - Block Public Access: ✅ Activado (privado)
  - Encryption: SSE-S3 (default)
- **13:40-13:45** Subí archivos a S3: index.html y style.css

#### Fase 3: CloudFront (Tiempo: ~20 min) ✅
- **13:45-13:55** Creé CloudFront distribution con OAC
  - Distribution ID: E1Z5S26EKQQHQC
  - URL: https://dj4feeq8z3amp.cloudfront.net
  - Default root object: index.html
  - Security: WAF protections enabled (monitor mode)
- **13:55-14:00** Bucket policy configurado automáticamente (OAC)
- **14:05** ✅ Website funcionando en CloudFront con HTTPS!

### 📝 Notas y Aprendizajes

**¿Qué aprendí hoy?**
- Git básico: clone, add, commit, push
- Estructura básica de HTML + CSS
- AWS tiene cuentas y necesitas permisos específicos para acceder

**¿Qué fue difícil?**
- Acceso inicial a AWS (resuelto)

**¿Qué preguntas tengo?**
- ¿Qué es exactamente S3 y por qué lo necesitamos?
- ¿Por qué el bucket debe ser privado si es un website público?

---

## Día 2 - Miércoles 19 de Febrero

### Tareas planificadas
- [ ] Crear S3 bucket en Sandbox account
- [ ] Subir archivos del website a S3
- [ ] Crear CloudFront distribution

### 📝 Notas y Aprendizajes
[Completar al final del día]

---

## Día 3 - Jueves 20 de Febrero

### Tareas planificadas
- [ ] Configurar OAC en CloudFront
- [ ] Actualizar S3 bucket policy
- [ ] Crear IAM user para GitHub Actions
- [ ] Configurar GitHub Actions workflow

### 📝 Notas y Aprendizajes
[Completar al final del día]

---

## Día 4 - Viernes 21 de Febrero

### Tareas planificadas
- [ ] Testing final del deployment automático
- [ ] Completar este log con conclusiones
- [ ] Preparar tour guiado con Luis

### 📝 Notas y Aprendizajes
[Completar al final del día]

---

## Conceptos Clave que Necesito Entender

### S3 (Simple Storage Service)
- **¿Qué es?** [Completar cuando lo entienda]
- **¿Por qué lo mantenemos privado?** [Completar cuando lo entienda]

### CloudFront
- **¿Qué es?** [Completar cuando lo entienda]
- **¿Qué es OAC?** [Completar cuando lo entienda]
- **¿Por qué usarlo en vez de hacer el bucket público?** [Completar cuando lo entienda]

### IAM (Identity and Access Management)
- **¿Qué es?** [Completar cuando lo entienda]
- **¿Qué es el principio de least privilege?** [Completar cuando lo entienda]

### CI/CD
- **¿Qué significa?** [Completar cuando lo entienda]
- **¿Cómo funciona GitHub Actions?** [Completar cuando lo entienda]

---

## Conclusiones Finales

[Completar al terminar el challenge]

**¿Qué fue lo más difícil del challenge?**

**¿Qué haría diferente la próxima vez?**

**¿Qué conceptos aún no tengo claros?**

**CloudFront URL del sitio final:**
