# Configuración de Cloudinary para Subida de Imágenes

## Problema Resuelto
Se eliminó la dependencia de la firma del backend para simplificar la subida de imágenes usando **unsigned upload preset**.

## Pasos para Configurar Cloudinary

### 1. Acceder a Cloudinary Dashboard
- Ir a: https://cloudinary.com/console
- Iniciar sesión con tu cuenta

### 2. Crear Unsigned Upload Preset

1. En el dashboard, ir a **Settings** (⚙️ arriba a la derecha)
2. Seleccionar **Upload** en el menú lateral
3. Scrollear hasta **Upload presets**
4. Click en **Add upload preset**

### 3. Configurar el Preset

**Nombre del preset:** `northpadel_unsigned`

**Configuración recomendada:**
- **Signing Mode:** Unsigned ✅ (MUY IMPORTANTE)
- **Folder:** `northpadel/canchas` (opcional pero recomendado)
- **Allowed formats:** jpg, jpeg, png, webp
- **Max file size:** 5 MB
- **Image transformations:**
  - Width: 1200px (max)
  - Height: 900px (max)
  - Crop mode: limit
  - Quality: auto:good
- **Format:** Auto (para optimización automática)

### 4. Guardar el Preset
Click en **Save**

### 5. Verificar la Configuración en el Código

El archivo `mobile/src/config/cloudinary.ts` debe tener:

```typescript
export const CLOUDINARY_CONFIG = {
  cloudName: 'dzgawfylm',  // ✅ Tu Cloud Name
  uploadPreset: 'northpadel_unsigned',  // ✅ El preset que creaste
};
```

## Resultado

Con esta configuración:
- ✅ Las imágenes se suben directamente a Cloudinary desde el móvil
- ✅ No se necesita endpoint backend para firmar las peticiones
- ✅ Las imágenes se optimizan automáticamente
- ✅ Se almacenan en la carpeta `northpadel/canchas`
- ✅ Proceso más rápido y simple

## Seguridad

El preset **unsigned** es seguro porque:
- Solo permite subir imágenes (no puede eliminar ni modificar)
- Tiene límites de tamaño configurados
- Solo acepta formatos específicos
- No expone credenciales sensibles

## Verificar que Funciona

1. Abre la app móvil
2. Ve a Admin → Canchas
3. Click en el botón (+) para crear cancha
4. Click en "Agregar foto"
5. Selecciona una imagen
6. Completa el formulario
7. Click en "Crear Cancha"

Si la cancha se crea con la imagen, ¡todo funciona correctamente! 🎉
