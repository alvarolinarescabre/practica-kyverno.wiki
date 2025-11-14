# ¡Bienvenidos a la práctica de Kyverno!

-----

### Práctica 0: Instalación de Kyverno en Minikube

**Objetivo:** Desplegar Kyverno en un clúster local de Minikube para preparar el entorno para las siguientes prácticas. Kyverno se instalará usando Helm, que es el método recomendado.

**Prerrequisitos:**

  * **Minikube** instalado: [Instrucciones de Minikube](https://minikube.sigs.k8s.io/docs/start/)
  * **Helm (v3+)** instalado: [Instrucciones de Helm](https://helm.sh/docs/intro/install/)
  * **kubectl** instalado y configurado para Minikube.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```bash
# 1. Instalar Kyverno:
helm upgrade --install kyverno kyverno/kyverno -n kyverno --create-namespace --version 3.1.0 --set features.policyExceptions.enabled=true --set features.policyExceptions.namespace="kyverno"
```

```bash
# 2. Instalar Policy Report UI:
helm repo add policy-reporter https://kyverno.github.io/policy-reporter
helm repo update

helm install policy-reporter policy-reporter/policy-reporter --create-namespace -n policy-reporter --set ui.enabled=true --set plugin.kyverno.enabled=true

kubectl port-forward service/policy-reporter-ui 8080:8080 -n policy-reporter
```
</details>

-----

## Nivel Básico

En este nivel, nos enfocaremos en reglas simples de `validate` (validación) y `mutate` (mutación).

-----

### Práctica 1: Requerir una Etiqueta Específica

**Objetivo:** Asegurar que todos los nuevos Pods tengan la etiqueta `app`.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` que valide la creación de Pods.
2.  La política debe verificar la existencia de `metadata.labels.app`.
3.  Intentar crear un Pod sin la etiqueta `app`. Debería fallar.
4.  Intentar crear un Pod con la etiqueta `app: myapp`. Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-app-label
spec:
  validationFailureAction: Enforce
  rules:
  - name: check-for-app-label
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: "La etiqueta 'app' es requerida."
      pattern:
        metadata:
          labels:
            app: "?*" # '?' = debe existir, '*' = cualquier valor
```
</details>
-----

### Práctica 2: Prohibir la Etiqueta vacías y `latest` en Imágenes

**Objetivo:** Evitar que los contenedores usen la etiqueta vacía y `latest` en sus imágenes.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` que valide los Pods.
2.  La política debe inspeccionar `spec.containers` y fallar si alguna imagen termina en `:latest` o vacía.
3.  Intentar crear un Pod con `image: nginx`. Debería fallar.
4.  Intentar crear un Pod con `image: nginx:latest`. Debería fallar.
5.  Intentar crear un Pod con `image: nginx:1.23`. Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-empty-and-latest-image-tags
spec:
  validationFailureAction: Enforce
  background: false
  rules:
  - name: require-image-tag-pod
    match:
      resources:
        kinds:
        - Pod
    validate:
      message: "Todas las imágenes de contenedores e initContainers deben incluir un tag explícito (ej. image:tag)."
      foreach:
      - list: "request.object.spec.containers"
        pattern:
          image: "*:*"
      - list: "request.object.spec.initContainers"
        pattern:
          image: "*:*"

  - name: ban-latest-tag-pod
    match:
      resources:
        kinds:
        - Pod
    validate:
      message: "Está prohibido usar el tag 'latest' en las imágenes."
      foreach:
      - list: "request.object.spec.containers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
      - list: "request.object.spec.initContainers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"

  - name: require-image-tag-workloads
    match:
      resources:
        kinds:
        - Deployment
        - StatefulSet
        - DaemonSet
        - ReplicaSet
        - Job
        - CronJob
        - PodTemplate
    validate:
      message: "Todas las imágenes en plantillas de Pod deben incluir un tag explícito (ej. image:tag)."
      foreach:
      - list: "request.object.spec.template.spec.containers"
        pattern:
          image: "*:*"
      - list: "request.object.spec.template.spec.initContainers"
        pattern:
          image: "*:*"
      - list: "request.object.spec.jobTemplate.spec.template.spec.containers"
        pattern:
          image: "*:*"
      - list: "request.object.spec.jobTemplate.spec.template.spec.initContainers"
        pattern:
          image: "*:*"

  - name: ban-latest-tag-workloads
    match:
      resources:
        kinds:
        - Deployment
        - StatefulSet
        - DaemonSet
        - ReplicaSet
        - Job
        - CronJob
        - PodTemplate
    validate:
      message: "Está prohibido usar el tag 'latest' en las imágenes de las plantillas de Pod."
      foreach:
      - list: "request.object.spec.template.spec.containers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
      - list: "request.object.spec.template.spec.initContainers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
      - list: "request.object.spec.jobTemplate.spec.template.spec.containers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
      - list: "request.object.spec.jobTemplate.spec.template.spec.initContainers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
```
</details>

-----

### Práctica 3: Añadir una Etiqueta por Defecto (Mutación)

**Objetivo:** Añadir automáticamente la etiqueta `owner: platform-team` a todos los nuevos `Namespaces` si no está presente.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de tipo `mutate`.
2.  La política debe aplicar un parche a los `Namespaces` en el evento `CREATE`.
3.  Crear un nuevo `Namespace` sin la etiqueta `owner`.
4.  Verificar el `Namespace` creado (usando `kubectl get ns <name> -o yaml`) y confirmar que la etiqueta fue añadida.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-owner-label
spec:
  rules:
  - name: add-owner-label
    match:
      any:
      - resources:
          kinds:
          - Namespace
    mutate:
      patchStrategicMerge:
        metadata:
          labels:
            +(owner): platform-team # '+' = añadir si no existe
```
</details>

-----

### Práctica 4: Requerir Límites de Recursos

**Objetivo:** Forzar a que todos los contenedores en un Pod definan `resources.limits.memory` y `resources.limits.cpu`.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de validación.
2.  La política debe verificar que `resources.limits` y sus subcampos `memory` y `cpu` existan para todos los contenedores.
3.  Intentar crear un Pod sin límites. Debería fallar.
4.  Intentar crear un Pod con límites definidos. Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-resource-limits
spec:
  validationFailureAction: Enforce
  rules:
  - name: check-resource-limits
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: "CPU y Memory limits son requeridos para todos los contenedores."
      pattern:
        spec:
          containers:
          - resources:
              limits:
                memory: "?*"
                cpu: "?*"
```
</details>

-----

### Práctica 5: Prohibir Creación de Recursos en `default`

**Objetivo:** Evitar que se creen nuevos `Pods` directamente en el namespace `default`.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` que aplique al namespace `default`.
2.  La política debe fallar cualquier intento de creación de `Pod`.
3.  Intentar crear un `Pod` en el namespace `default`. Debería fallar.
4.  Intentar crear un `Pod` en otro namespace (ej: `kube-system`). Debería tener éxito (asumiendo que no hay otras políticas).

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-pods-in-default
spec:
  validationFailureAction: Enforce
  rules:
  - name: block-default-ns-pods
    match:
      any:
      - resources:
          kinds:
          - Pod
          namespaces:
          - default
    validate:
      message: "No se permite crear Pods en el namespace 'default'."
      deny: {} # Denegar cualquier recurso que coincida
```
</details>

-----

### Práctica 6: Forzar `imagePullPolicy: IfNotPresent` (Mutación)

**Objetivo:** Establecer `imagePullPolicy` a `IfNotPresent` por defecto para todos los contenedores si se especifica o no.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de mutación.
2.  Usar un ancla `(imagePullPolicy)`.
3.  Crear un `Pod` sin `imagePullPolicy`.
4.  Inspeccionar el Pod (`kubectl get pod <name> -o yaml`) y verificar que `imagePullPolicy: IfNotPresent` fue añadido.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: default-imagepullpolicy
spec:
  rules:
  - name: set-default-imagepullpolicy
    match:
      any:
      - resources:
          kinds:
          - Pod
    mutate:
      patchStrategicMerge:
        spec:
          containers:
          - (image): "*" # Ancla: aplicar a todos los contenedores
            imagePullPolicy: "IfNotPresent"
```
</details>

-----

## Nivel Intermedio

Aquí introducimos reglas de `generate`, uso de `context` (ConfigMaps) y validaciones más complejas (JMESPath).

-----

### Práctica 7: Restringir Registros de Imágenes

**Objetivo:** Permitir imágenes solo de registros corporativos (ej: `gcr.io` o `mycorp.registry.io`).

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de validación.
2.  La política debe iterar sobre los contenedores y usar una expresión `JMESPath` para validar el inicio del nombre de la imagen.
3.  Intentar crear un Pod con `image: nginx`. Debería fallar (es de `docker.io`).
4.  Intentar crear un Pod con `image: gcr.io/google-containers/pause:3.2`. Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-image-registries
spec:
  validationFailureAction: Enforce
  rules:
  - name: validate-registries
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: "Imagen debe provenir de 'gcr.io' o 'mycorp.registry.io'."
      foreach:
      - list: "request.object.spec.containers"
        pattern:
          image: "gcr.io/*|mycorp.registry.io/*"
```
</details>

-----

### Práctica 8: Generar una `NetworkPolicy` por Defecto

**Objetivo:** Crear automáticamente una `NetworkPolicy` de "denegar todo" (`default-deny`) cada vez que se crea un nuevo `Namespace`.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de tipo `generate`.
2.  La política debe activarse en la creación de un `Namespace`.
3.  La política debe generar un recurso `NetworkPolicy` dentro de ese nuevo namespace.
4.  Crear un `Namespace` llamado `test-ns`.
5.  Verificar que la `NetworkPolicy` `default-deny` existe en `test-ns`.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: default-network-policy
spec:
  rules:
  - name: generate-default-netpol
    match:
      any:
      - resources:
          kinds:
          - Namespace
    generate:
      apiVersion: networking.k8s.io/v1
      kind: NetworkPolicy
      name: default-deny
      namespace: "{{request.object.metadata.name}}" # Generar en el NS recién creado
      data:
        spec:
          podSelector: {}
          policyTypes:
          - Ingress
          - Egress
```
</details>

-----

### Práctica 9: Prohibir Servicios `LoadBalancer`

**Objetivo:** Evitar que los usuarios creen Servicios de tipo `LoadBalancer` para controlar costos.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de validación que aplique a `Services`.
2.  La política debe verificar que `spec.type` no sea `LoadBalancer`.
3.  Intentar crear un `Service` con `type: LoadBalancer`. Debería fallar.
4.  Intentar crear un `Service` con `type: ClusterIP` o `NodePort`. Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-loadbalancer
spec:
  validationFailureAction: Enforce
  rules:
  - name: block-lb-services
    match:
      any:
      - resources:
          kinds:
          - Service
    validate:
      message: "Servicios de tipo LoadBalancer están prohibidos."
      pattern:
        spec:
          type: "!LoadBalancer"
```

</details>

-----

### Práctica 10: Validar Etiquetas contra un `ConfigMap`

**Objetivo:** Asegurar que la etiqueta `env` en un Pod solo contenga valores definidos en un `ConfigMap` central (ej: `prod`, `staging`, `dev`).

**Pasos a realizar:**

1.  Crear un `ConfigMap` (ej: `allowed-envs`) con los valores permitidos: `data: { "envs": "prod,staging,dev" }`.
2.  Crear una `ClusterPolicy` que use `context` para leer este `ConfigMap`.
3.  La política debe validar `metadata.labels.env` del Pod contra los valores del `ConfigMap`.
4.  Intentar crear un Pod con `env: staging`. Debería tener éxito.
5.  Intentar crear un Pod con `env: test`. Debería fallar.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: validate-env-label
spec:
  validationFailureAction: Enforce
  background: false
  rules:
  - name: check-env-label
    match:
      any:
      - resources:
          kinds:
          - Pod
    context:
    - name: allowedenvs
      configMap:
        name: allowed-envs
        namespace: default
    validate:
      message: "La etiqueta 'env' debe ser una de las permitidas en el ConfigMap 'allowed-envs'."
      deny:
        conditions:
          any:
          - key: "{{ request.object.metadata.labels.env || '' }}"
            operator: AnyNotIn
            value: "{{ allowedenvs.data.envs }}"
```
</details>

-----

### Práctica 11: Añadir un Contenedor *Sidecar* (Mutación)

**Objetivo:** Inyectar automáticamente un sidecar (ej: un proxy de logging) en cada Pod creado.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de mutación.
2.  La política debe usar `patchStrategicMerge` para añadir una definición de contenedor a `spec.containers`.
3.  Crear un Pod simple (ej: `nginx`).
4.  Inspeccionar el Pod (`kubectl describe pod <name>`) y verificar que el contenedor sidecar está presente y corriendo.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-logging-sidecar
spec:
  rules:
  - name: inject-sidecar
    match:
      any:
      - resources:
          kinds:
          - Pod
    mutate:
      patchStrategicMerge:
        spec:
          containers:
          - name: logging-proxy
            image: fluentd:v1.19-1
            resources:
              limits:
                memory: "128Mi"
                cpu: "100m"
```

</details>

-----

### Práctica 12: Prohibir `hostPath`

**Objetivo:** Por razones de seguridad, prohibir el uso de volúmenes `hostPath` en los Pods.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de validación.
2.  La política debe verificar que ningún volumen en `spec.volumes` tenga el campo `hostPath` definido.
3.  Intentar crear un Pod con un volumen `hostPath`. Debería fallar.
4.  Intentar crear un Pod con un volumen `emptyDir`. Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-hostpath
spec:
  validationFailureAction: Enforce
  background: true
  rules:
  - name: check-hostpath
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: "Volúmenes 'hostPath' están prohibidos."
      deny:
        conditions:
          any:
          - key: "{{ request.object.spec.volumes[?hostPath] | length(@) }}"
            operator: GreaterThan
            value: 0
```
</details>

-----

### Práctica 13: Requerir Anotaciones Específicas en `Ingress`

**Objetivo:** Asegurar que todos los `Ingress` tengan la anotación `kubernetes.io/ingress.class` para definir su controlador.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` de validación para `Ingress`.
2.  Validar la existencia de `metadata.annotations."kubernetes.io/ingress.class"`.
3.  Intentar crear un `Ingress` sin esa anotación. Debería fallar.
4.  Intentar crear un `Ingress` con la anotación (ej: `nginx`). Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-ingress-class
spec:
  validationFailureAction: Enforce
  rules:
  - name: check-ingress-class
    match:
      any:
      - resources:
          kinds:
          - Ingress
    validate:
      message: "La anotación 'kubernetes.io/ingress.class' es requerida."
      pattern:
        metadata:
          annotations:
            "kubernetes.io/ingress.class": "?*"
```
</details>

-----

### Práctica 14: Validar Unicidad de Host en `Ingress` (Uso de `apiCall`)

**Objetivo:** Evitar que dos `Ingress` reclamen el mismo nombre de host.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` que use `context` y `apiCall` para buscar `Ingress` existentes.
2.  La política debe comparar los hosts del nuevo `Ingress` con los hosts ya existentes en el clúster.
3.  Crear un `Ingress` `app1.example.com`. Debería tener éxito.
4.  Intentar crear *otro* `Ingress` (en cualquier namespace) para `app1.example.com`. Debería fallar.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: unique-ingress-host
spec:
  validationFailureAction: Enforce
  background: false
  rules:
  - name: check-host-uniqueness
    match:
      any:
      - resources:
          kinds:
          - Ingress
    context:
    - name: allhosts
      apiCall:
        urlPath: "/apis/networking.k8s.io/v1/ingresses"
        jmesPath: "items[].spec.rules[].host"
    - name: currentnamespace
      variable:
        value: "{{ request.object.metadata.namespace }}"
        jmesPath: '@'
    - name: currentname
      variable:
        value: "{{ request.object.metadata.name }}"
        jmesPath: '@'
    preconditions:
      all:
      - key: "{{ request.operation || 'CREATE' }}"
        operator: AnyIn
        value:
        - CREATE
        - UPDATE
    validate:
      message: "El host ya está en uso por otro Ingress."
      foreach:
      - list: "request.object.spec.rules[?host]"
        deny:
          conditions:
            any:
            - key: "{{ element.host }}"
              operator: AnyIn
              value: "{{ allhosts }}"
```

</details>

-----

## Nivel Avanzado

En este nivel, combinamos `apiCall`, `verifyImages` (firmas), `PolicyException` y mutaciones complejas.

-----

### Práctica 15: Verificar Firmas de Imágenes con Cosign

**Objetivo:** Asegurar que solo se desplieguen imágenes firmadas con una clave Cosign específica.

**Pasos a realizar:**

1.  (Prerrequisito) Tener una clave pública de Cosign (ej: `cosign.pub`) disponible como un secreto o en un formato accesible.
2.  Crear una `ClusterPolicy` con una regla `verifyImages`.
3.  Configurar la política para que use la clave pública para verificar las imágenes.
4.  Intentar desplegar una imagen no firmada. Debería fallar.
5.  Intentar desplegar una imagen firmada con esa clave. Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

Instalamos **Cosign**:

```bash
LATEST_VERSION=$(curl https://api.github.com/repos/sigstore/cosign/releases/latest | grep tag_name | cut -d : -f2 | tr -d "v\", ")
curl -O -L "https://github.com/sigstore/cosign/releases/latest/download/cosign_${LATEST_VERSION}_amd64.deb"
sudo dpkg -i cosign_${LATEST_VERSION}_amd64.deb
```

Generamos el par de llaves de **Cosign**:

```bash
cosign generate-key-pair
```

Crear secret con la clave pública

```bash
kubectl create secret generic cosign-public-key \
  -n kyverno \
  --from-file=cosign.pub=cosign.pub
```

Verificar

```bash
kubectl get secret cosign-public-key -n kyverno -o yaml
```

Ver y copiar la llave pública de **Cosign**:

```bash
cat cosign.pub
```

Ahora creamos el **ClusterPolicy** con la llave anteriormente copiada:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signatures
spec:
  validationFailureAction: Enforce
  background: false
  webhookTimeoutSeconds: 30
  failurePolicy: Fail
  rules:
  - name: check-image-signature
    match:
      any:
      - resources:
          kinds:
          - Pod
    verifyImages:
    - imageReferences:
      - "gcr.io/google-containers/pause:*"
      attestors:
      - count: 1
        entries:
        - keys:
            publicKeys: |
              -----BEGIN PUBLIC KEY-----
              MFkwEwYHK...
              -----END PUBLIC KEY-----
```
</details>

-----

### Práctica 16: Prohibir Permisos Sensibles en `Roles`

**Objetivo:** Evitar que se creen `Roles` o `ClusterRoles` que otorguen permisos sobre `secrets` o `configmaps`.

**Pasos a realizar:**

1.  Crear una `ClusterPolicy` que valide `Role` y `ClusterRole`.
2.  Intentar crear un `Role` que dé `get` a `pods`. Debería tener éxito.
3.  Intentar crear un `Role` que dé `get` o `list` a `secrets`. Debería fallar.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-sensitive-role-permissions
spec:
  validationFailureAction: Enforce
  rules:
  - name: check-role-rules
    match:
      any:
      - resources:
          kinds:
          - Role
          - ClusterRole
    validate:
      message: "Roles no pueden otorgar permisos sobre 'secrets', 'configmaps'."
      deny:
          conditions:
            any:
            - key: ["get","list","watch"]
              operator: AnyIn
              value: "{{ request.object.rules[?resources.contains(@,'secrets')].verbs[] }}"
            - key: ["get","list","watch"]
              operator: AnyIn
              value: "{{ request.object.rules[?resources.contains(@,'configmaps')].verbs[] }}"
```
</details>

-----

### Práctica 17: Mutación Basada en Anotación de Namespace

**Objetivo:** Añadir un `nodeSelector` a los Pods basado en una anotación (ej: `team: billing`) presente en el `Namespace` donde se crea el Pod.

**Pasos a realizar:**

1.  Anotar un namespace: `kubectl annotate ns my-ns team=billing`.
2.  Crear una `ClusterPolicy` de mutación que use `context` y `apiCall` para leer las anotaciones del `Namespace` del Pod (`{{request.namespace}}`).
3.  La política debe parchear `spec.nodeSelector` en el Pod.
4.  Crear un anotacion en el Namespace **default**: `kubectl annotate namespace default team=backend --overwrite`.
5.  Verificar que el Pod tiene `nodeSelector: { team: billing }`.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: mutate-nodeselector-from-ns
spec:
  background: true
  rules:
  - name: add-team-nodeselector
    match:
      any:
      - resources:
          kinds:
          - Pod
    context:
    - name: nsAnnotations
      apiCall:
        urlPath: "/api/v1/namespaces/{{ request.namespace }}"
        jmesPath: "metadata.annotations"
    preconditions:
      all:
      - key: "{{ nsAnnotations.team || '' }}"
        operator: NotEquals
        value: ""
    mutate:
      patchStrategicMerge:
        spec:
          nodeSelector:
            team: "{{ nsAnnotations.team }}"
```
</details>

-----

### Práctica 18: Generar `RoleBinding` para `ServiceAccounts`

**Objetivo:** Al crear un `ServiceAccount`, generar automáticamente un `RoleBinding` que le asigne un `ClusterRole` predefinido (ej: `view`) dentro de su propio namespace.

**Pasos a realizar:**

1.  Asegurarse de que el `ClusterRole` `view` existe.
2.  Crear una `ClusterPolicy` de tipo `generate`.
3.  La política debe activarse al crear `ServiceAccount`.
4.  Debe generar un `RoleBinding` usando el nombre y namespace del `ServiceAccount` creado.
5.  Crear un `ServiceAccount` `my-app-sa` en `test-ns`.
6.  Verificar que existe un `RoleBinding` en `test-ns` que vincula `my-app-sa` al rol `view`.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-sa-rolebinding
spec:
  rules:
  - name: bind-sa-to-view
    match:
      any:
      - resources:
          kinds:
          - ServiceAccount
    generate:
      apiVersion: rbac.authorization.k8s.io/v1
      kind: RoleBinding
      name: "{{request.object.metadata.name}}-view-binding"
      namespace: "{{request.namespace}}"
      synchronize: true
      data:
        roleRef:
          apiGroup: rbac.authorization.k8s.io
          kind: ClusterRole
          name: view
        subjects:
        - kind: ServiceAccount
          name: "{{request.object.metadata.name}}"
          namespace: "{{request.namespace}}"
```
</details>

-----

### Práctica 19: Usar `PolicyException`

**Objetivo:** Crear y configurar una PolicyException en Kyverno para permitir excepciones específicas a políticas de seguridad.


**Pasos a realizar:**

1.  Crear una ClusterPolicy Estricta.
2.  Verificar que la Política Funciona.
3.  Crear un Namespace para Excepciones.
4.  Crear la PolicyException.
5.  Probar la Excepción.
6.  Verificar que la Política Sigue Activa en Otros Namespaces.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-empty-and-latest-image-tags
spec:
  validationFailureAction: Enforce
  background: false
  rules:
  - name: require-image-tag-pod
    match:
      resources:
        kinds:
        - Pod
    validate:
      message: "Todas las imágenes de contenedores e initContainers deben incluir un tag explícito (ej. image:tag)."
      foreach:
      - list: "request.object.spec.containers"
        pattern:
          image: "*:*"
      - list: "request.object.spec.initContainers"
        pattern:
          image: "*:*"

  - name: ban-latest-tag-pod
    match:
      resources:
        kinds:
        - Pod
    validate:
      message: "Está prohibido usar el tag 'latest' en las imágenes."
      foreach:
      - list: "request.object.spec.containers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
      - list: "request.object.spec.initContainers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"

  - name: require-image-tag-workloads
    match:
      resources:
        kinds:
        - Deployment
        - StatefulSet
        - DaemonSet
        - ReplicaSet
        - Job
        - CronJob
        - PodTemplate
    validate:
      message: "Todas las imágenes en plantillas de Pod deben incluir un tag explícito (ej. image:tag)."
      foreach:
      - list: "request.object.spec.template.spec.containers"
        pattern:
          image: "*:*"
      - list: "request.object.spec.template.spec.initContainers"
        pattern:
          image: "*:*"
      - list: "request.object.spec.jobTemplate.spec.template.spec.containers"
        pattern:
          image: "*:*"
      - list: "request.object.spec.jobTemplate.spec.template.spec.initContainers"
        pattern:
          image: "*:*"

  - name: ban-latest-tag-workloads
    match:
      resources:
        kinds:
        - Deployment
        - StatefulSet
        - DaemonSet
        - ReplicaSet
        - Job
        - CronJob
        - PodTemplate
    validate:
      message: "Está prohibido usar el tag 'latest' en las imágenes de las plantillas de Pod."
      foreach:
      - list: "request.object.spec.template.spec.containers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
      - list: "request.object.spec.template.spec.initContainers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
      - list: "request.object.spec.jobTemplate.spec.template.spec.containers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
      - list: "request.object.spec.jobTemplate.spec.template.spec.initContainers"
        deny:
          conditions:
            any:
            - key: "{{ split(element.image, ':')[-1] }}"
              operator: Equals
              value: "latest"
```

Verificamos que la política funciona:

```yaml
kubectl run nginx-test --image=nginx:latest -n chamo
```

Creamos un **Namespace** para Excepciones

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: chamo
  labels:
    environment: development
```

Crear la PolicyException

```yaml
kind: PolicyException
metadata:
  name: allow-latest-images-exception
  namespace: kyverno
  annotations:
    description: "Permite usar imágenes sin tag o con tag 'latest' en el namespace dev-team"
spec:
  exceptions:
  - policyName: disallow-empty-and-latest-image-tags
    ruleNames:
    - require-image-tag-pod
    - ban-latest-tag-pod
    - require-image-tag-workloads
    - ban-latest-tag-workloads
  match:
    any:
    - resources:
        kinds:
        - Pod
        - Deployment
        - StatefulSet
        - DaemonSet
        - ReplicaSet
        - Job
        - CronJob
        - PodTemplate
        namespaces:
        - chamo
```

Probar la Excepción

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-dev-sin-recursos
  namespace: dev-team
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

Verificación Final

1. Verificar políticas activas

```bash
kubectl get clusterpolicy
kubectl describe clusterpolicy require-resources
```

2. Verificar excepciones

```bash
kubectl get policyexception -A
kubectl get policyexception -n chamo -o yaml
```

3. Verificar pods creados

```bash
kubectl get pods -n chamo
kubectl get pods -n default
```

4. Ver reportes de Kyverno

```bash
kubectl get policyreport -A
kubectl describe policyreport -n chamo
```

</details>

-----

### Práctica 20: Sincronizar un `ConfigMap` a todos los Namespaces

**Objetivo:** Mantener una copia de un `ConfigMap` central (ej: `global-config`) en todos los `Namespaces` (excepto los de sistema).

**Pasos a realizar:**

1.  Crear el `ConfigMap` maestro en un namespace (ej: `default`).
2.  Crear una `ClusterPolicy` de tipo `generate` que se active en la creación de `Namespace`.
3.  La política debe usar `clone` para copiar el `ConfigMap` maestro al nuevo `Namespace`.
4.  Usar `exclude` para evitar copiarlo a `kube-system` o `kyverno`.
5.  Crear un `Namespace` `app-ns-1`.
6.  Verificar que `global-config` existe en `app-ns-1`.

**Solución:**
<details>
<summary><b>Solución</b></summary>

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: sync-global-configmap
spec:
  rules:
  - name: clone-configmap
    match:
      any:
      - resources:
          kinds:
          - Namespace
    exclude:
      any:
      - resources:
          namespaces:
          - kube-system
          - kube-public
          - kube-node-lease
          - kyverno
    generate:
      apiVersion: v1
      kind: ConfigMap
      name: global-config
      namespace: "{{request.object.metadata.name}}" # Clonar al nuevo NS
      clone:
        namespace: default # NS del ConfigMap maestro
        name: global-config
```
</details>

-----

### Práctica 21: Forzar Estándares de Seguridad de Pods (Restricted)
Objetivo: Implementar el perfil "Restricted" (Restringido) de los [Estándares de Seguridad de Pods (PSS)](https://kubernetes.io/docs/concepts/security/pod-security-standards/) de Kubernetes. Esta es una política de "defensa en profundidad" que bloquea la mayoría de los vectores de ataque comunes.

Pasos a realizar:

Crear una **ClusterPolicy** de validación que se aplique a los **Pods**.

La política debe usar foreach para inspeccionar todos los containers e initContainers.

La política debe forzar:

   - allowPrivilegeEscalation: false

   - runAsNonRoot: true (o un runAsUser > 0)

   - capabilities.drop: ["ALL"]

   - seccompProfile.type: "RuntimeDefault" o "Localhost"

Intentar desplegar un Pod simple (como nginx), que se ejecuta como root. Debería fallar.

Intentar desplegar un Pod configurado explícitamente para cumplir con estas reglas. Debería tener éxito.

**Solución:**
<details>
<summary><b>Solución</b></summary>

1. La ClusterPolicy de Kyverno (PSS Restricted)

Esta `ClusterPolicy` aplica las cuatro reglas que has especificado. Utiliza `foreach` para iterar sobre todos los `containers` e `initContainers` y un `anyPattern` para manejar la condición "OR" de `runAsNonRoot` / `runAsUser`.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: pss-restricted
  annotations:
    policies.kyverno.io/title: "Forzar Perfil PSS Restricted"
    policies.kyverno.io/category: "Pod Security Standards (Restricted)"
    policies.kyverno.io/description: >-
      Esta política aplica los estándares 'Restricted' de seguridad de Pods (PSS).
      Bloquea la escalada de privilegios, exige correr como no-root,
      elimina todas las capabilities y exige un perfil seccomp seguro.
spec:
  validationFailureAction: Enforce # Bloquea los Pods que no cumplan
  background: true                 # Escanea también recursos existentes
  rules:
  - name: "enforce-pss-restricted-profile"
    match:
      any:
      - resources:
          kinds:
            - Pod
    validate:
      message: >-
        El Pod viola el perfil 'Restricted' de PSS. Todos los contenedores
        (incluyendo initContainers) deben cumplir:
        1. allowPrivilegeEscalation: false
        2. runAsNonRoot: true (o runAsUser > 0)
        3. capabilities.drop: ["ALL"]
        4. seccompProfile.type: "RuntimeDefault" o "Localhost"
      # Usamos foreach para aplicar las reglas a CADA contenedor
      foreach:
      - list: "request.object.spec.containers | [] + request.object.spec.initContainers | []"
        # Usamos anyPattern para manejar la lógica OR de runAsNonRoot / runAsUser
        anyPattern:
        # Escenario 1: Cumple usando runAsNonRoot: true
        - securityContext:
            # Regla 1:
            allowPrivilegeEscalation: false
            # Regla 3:
            capabilities:
              drop: ["ALL"]
            # Regla 4:
            seccompProfile:
              type: "RuntimeDefault | Localhost" # Kyverno usa "|" como OR para valores
            # Regla 2 (Opción A):
            runAsNonRoot: true
            
        # Escenario 2: Cumple usando runAsUser > 0
        - securityContext:
            # Regla 1:
            allowPrivilegeEscalation: false
            # Regla 3:
            capabilities:
              drop: ["ALL"]
            # Regla 4:
            seccompProfile:
              type: "RuntimeDefault | Localhost"
            # Regla 2 (Opción B):
            runAsUser: ">0" # Kyverno entiende operadores de comparación
```

**Para aplicar esta política:**

```bash
kubectl apply -f ruta/a/esta/politica.yaml
```

-----

2. Prueba de Fallo (Pod no Cumple)

Este es un Pod `nginx` estándar. Falla la validación por múltiples razones:

  * Se ejecuta como `root` (UID 0).
  * No define `allowPrivilegeEscalation: false`.
  * No define `capabilities.drop: ["ALL"]`.
  * No define `seccompProfile`.

<!-- end list -->

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-que-falla
  labels:
    app: test-fail
spec:
  containers:
  - name: nginx
    image: nginx:latest
```

**Resultado esperado al intentar aplicarlo:**

```bash
$ kubectl apply -f pod-fail.yaml
Error from server:
admission webhook "validate.kyverno.svc" denied the request:

resource Pod/default/pod-que-falla was blocked due to the following policies:

pss-restricted:
  enforce-pss-restricted-profile: 'validation error: El Pod viola el perfil ''Restricted''
    de PSS. Todos los contenedores (incluyendo initContainers) deben cumplir:
    1. allowPrivilegeEscalation: false 2. runAsNonRoot: true (o runAsUser > 0)
    3. capabilities.drop: ["ALL"] 4. seccompProfile.type: "RuntimeDefault" o "Localhost".
    Rule enforce-pss-restricted-profile failed at path /spec/containers/0/securityContext/'
```

-----

3. Prueba

Este Pod (usando `busybox`) define explícitamente un `securityContext` que cumple con **todas** las reglas de la política "Restricted".

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-que-pasa
  labels:
    app: test-pass
spec:
  containers:
  - name: busybox
    image: busybox:1.36
    # Comando para mantener el Pod en ejecución
    command: ["sh", "-c", "sleep 3600"]
    
    # Contexto de seguridad que CUMPLE con la política
    securityContext:
      # Regla 1:
      allowPrivilegeEscalation: false
      
      # Regla 2 (Cumple ambas opciones):
      runAsNonRoot: true
      runAsUser: 1001   # Un UID > 0
      
      # Regla 3:
      capabilities:
        drop:
        - "ALL"
        
      # Regla 4:
      seccompProfile:
        type: "RuntimeDefault"
```

**Resultado esperado al intentar aplicarlo:**

```bash
$ kubectl apply -f pod-pass.yaml
pod/pod-que-pasa created
```

El Pod se crea exitosamente porque su `securityContext` pasa la validación de la política de Kyverno.

</details>

-----

### Práctica 22: Solvertar el problema CVE-2021-44228
Objetivo: Solvertar el problema CVE-2021-44228.

Pasos a realizar:

   1. Investigar que es el CVE-2021-44228.

   2. Crear una ClusterPolicy de mutación que se aplique a los Pods.

**NOTA**: Usar la documentación de políticas de **Kyverno** que [está acá](https://kyverno.io/policies/).