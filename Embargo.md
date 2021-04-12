El módulo de Embargo es utilizado para asignar embargos sobre los ítems del repositorio. Un **embargo** es una restricción sobre el acceso a un determinado ítem luego de su publicación durante un determinado *período de tiempo*, ya sea a sus metadatos y bitstreams, o únicamente a sus bitstreams. Durante este período de tiempo, sólo el submitter de una publicación (o algun usuario con permiso de ADMIN sobre la misma) puede acceder al contenido embargado y la publicación se mantiene restringida al resto del público.

# Configuración

### Simple/Avanzado

Existen lo siguientes tipos de embargo:

* **Embargo simple**: Mediante el embargo simple se puede definir un embargo ligado a una fecha específica, que se aplica a los permisos de lectura de todos los usuarios anónimos. El embargo simple asume que la fecha de embargo inicia al momento de realizar el submission, por lo que solo se configura la fecha de fin de embargo.

* **Embargo avanzado**: El embargo avanzado está orientado a usuarios con conocimiento de los grupos de DSpace y como funcionan las Resource Policies. Este embargo le da la posibilidad al usuario de manejar las Policies de forma manual estableciendo politicas de embargo mas refinadas.

Para establecer el tipo de embargo (simple o avanzado) es necesario *configurar* la propiedad _webui.submission.restrictstep.enableAdvancedForm_ del archivo dspace.cfg. Por defecto el valor de la propiedad es _false_, lo que implica que se utiliza el modo de embargo simple, para utilizar el modo avanzado se debe asignar el valor _true_ a la propiedad.

https://wiki.duraspace.org/display/DSDOC6x/Embargo#Embargo-SimpleEmbargoSettings

### Submission

Para habilitar el embargo es necesario adaptar el archivo item-submission.xml ubicado en el directorio de configuración, este archivo especifica que pasos se llevan a cabo durante el proceso de submission de un ítem, el embargo es uno de estos pasos.

El embargo se puede aplicar tanto a nivel de ítem (_AccessStep_) como de bitstream (_UploadWithEmbargoStep_) (Si se habilita este _step_ es necesario deshabilitar el _UploadStep_ que esta habilitado por defecto).

Estas son las secciónes del archivo que son necesarias modificar, descomentando los _step_ que se deseen integrar al submission

```xml
<!--Step 3 will be to Manage Item access.-->
<step>
  <heading>submit.progressbar.access</heading>
  <processing-class>org.dspace.submit.step.AccessStep</processing-class>
  <jspui-binding>org.dspace.app.webui.submit.step.JSPAccessStep</jspui-binding>
  <xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.AccessStep</xmlui-binding>
  <workflow-editable>true</workflow-editable>
</step>
 
<!-- Step 4 Upload Item with Embargo Features (not supported in JSPUI)
to enable this step, please make sure to comment-out the previous step "UploadStep"-->
<step>
  <heading>submit.progressbar.upload</heading>
  <processing-class>org.dspace.submit.step.UploadWithEmbargoStep</processing-class>
  <jspui-binding>org.dspace.app.webui.submit.step.JSPUploadWithEmbargoStep</jspui-binding>
  <xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.UploadWithEmbargoStep</xmlui-binding>
  <workflow-editable>true</workflow-editable>
</step>
```

# Funcionamiento del módulo de embargo actual
El módulo de embargo actual se basa en la existencia de "Resource Policies" restrictivas sobre el acceso a un determinado ítem. Una [ResourcePolicy](https://wiki.duraspace.org/display/DSDOC6x/Embargo#Embargo-ResourcePolicy) es un elemento del modelo de DSpace que determina permisos sobre los DSpaceObjects que habitan el repositorio, p.e. permiso de LECTURA, MODIFICACIÓN, etc.

A través del uso del módulo de Embargo durante el Submission, estas ResourcePolicy son creadas automáticamente cada vez que asignamos un embargo, y son guardadas en la base de datos un elemento como el que sigue:


policy_id | resource_type_id | resource_id | action_id | start_date | end_date |  rpname  | rptype | rpdescription | eperson_id | epersongroup_id  | dspace_object
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
37266 |  2 | 736 | 0 | 2017-06-29 |  |  | TYPE_CUSTOM | Licencia Elsevier |  | 1a93579f-b8dc-XXXX-YYYY-b7fe91083763 | 47140beb-2650-AAAA-BBBB-28d0b1ee3b98

Esta Resource Policy dice lo siguiente:
> El grupo **Anonymous** (1a93579f-b8dc-XXXX-YYYY-b7fe91083763) tendrá permiso de [LECTURA](https://github.com/sedici/DSpace/blob/sedici_master/dspace-api/src/main/java/org/dspace/core/Constants.java#L75) sobre el DSpaceObject con id '47140beb-2650-AAAA-BBBB-28d0b1ee3b98' a partir del día **2017-06-29**.

Previa a la fecha indicada, el acceso está restringido a cualquier Anonymous que entre a DSpace.

