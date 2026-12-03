# Riverpod

Riverpod es un framework de **gestión de estado, inyección de dependencias y cacheo reactivo** para Dart/Flutter, creado por Rémi Rousselet (el mismo autor de `provider`). Su nombre es un anagrama de "Provider".

No es un simple contenedor de estado: los providers son objetos declarativos, globales y testeables que se pueden componer entre sí, se recalculan cuando cambian sus dependencias y se destruyen automáticamente cuando dejan de usarse.

- Documentación oficial: https://riverpod.dev
- Repositorio: https://github.com/rrousselGit/riverpod
- Paquete: https://pub.dev/packages/flutter_riverpod
- Licencia: MIT

> **Versión de referencia:** Riverpod 3.x. Al momento de escribir este documento la última versión publicada es `flutter_riverpod 3.5.0` (noviembre 2026). Riverpod 3.0 se publicó en septiembre de 2025 y se describe a sí mismo como una versión de transición hacia una API más simple y unificada; el changelog advierte que podría llegar una 4.0 relativamente pronto. Los conceptos de este documento aplican a 3.x; si el proyecto usa 2.x, revisar la guía de migración.

---

## Índice

- [Características](#características)
- [Arquitectura](#arquitectura)
- [Conceptos](#conceptos)
- [Casos de uso](#casos-de-uso)
- [Recomendaciones](#recomendaciones)
- [Limitaciones](#limitaciones)
- [Comparaciones](#comparaciones)
- [Instalación y primer ejemplo](#instalación-y-primer-ejemplo)
- [Migración desde 2.x](#migración-desde-2x)
- [Referencias](#referencias)

---

## Características

### Principales

- **Estado global sin `BuildContext`**: los providers viven fuera del árbol de widgets, por lo que se pueden leer desde cualquier lugar (incluidos tests y código que no es UI).
- **Reactividad por dependencias**: si un provider hace `ref.watch(otroProvider)`, se recalcula automáticamente cuando el otro cambia. No hay que registrar listeners manualmente.
- **Cacheo integrado**: el resultado de un provider se conserva mientras haya consumidores; al dejar de usarse se puede destruir automáticamente (`autoDispose`).
- **Manejo nativo de asincronía**: `FutureProvider`, `StreamProvider`, `AsyncNotifier` y `AsyncValue` modelan `loading`, `data` y `error` sin código repetitivo.
- **Inyección de dependencias**: los providers son el grafo de dependencias de la app; se sustituyen por mocks con `overrides` en tests o en runtime.
- **Testeabilidad**: `ProviderContainer` permite probar lógica sin levantar widgets; `ProviderContainer.test()` simplifica el ciclo de vida.
- **Seguridad en compilación (con code generation)**: `riverpod_generator` + `riverpod_lint` detectan providers mal usados, scoping incorrecto y dependencias faltantes.
- **Escalable por composición**: providers pequeños y derivados, en lugar de un único store gigante.
- **Families**: un mismo provider parametrizado por argumento (por ejemplo, `todoProvider(id)`), con cache independiente por argumento.
- **Scoping**: `ProviderScope` permite sobrescribir o aislar providers por subárbol (multi-tenant, tests, features).
- **DevTools y observadores**: inspección del grafo, estados y eventos mediante `ProviderObserver` y la extensión de DevTools.

### Novedades relevantes de 3.x

- **Reintento automático**: un provider que falla al inicializar se reintenta con backoff exponencial (por defecto hasta 10 veces, 200 ms → 6.4 s), ignorando `Error` y `ProviderException`. Configurable global o por provider.
- **`Ref.mounted`**: permite comprobar si el provider sigue vivo después de un `await` antes de escribir estado.
- **Pausa/reanudación**: los listeners de widgets no visibles se pausan usando `TickerMode`; un provider usado solo por providers pausados también se pausa. Ahorra recursos (websockets, streams, polling).
- **API unificada**: un solo `Ref` (sin `FutureProviderRef`, etc.), `Notifier` absorbe `AutoDisposeNotifier`/`FamilyNotifier`, y `StateProvider`/`StateNotifierProvider`/`ChangeNotifierProvider` pasan a `legacy.dart` como desaconsejados.
- **`AsyncValue` sellado**: permite `switch` exhaustivo sobre `AsyncData`/`AsyncError`/`AsyncLoading`.
- **Mutations (experimental)**: mecanismo para modelar efectos secundarios (enviar formulario, botón) con estados `idle/pending/error/success`.
- **Persistencia offline (experimental)**: cacheo automático del estado de providers en base de datos; SQLite vía `riverpod_sqflite`.
- **Nuevas utilidades de test**: `ProviderContainer.test()`, `overrideWithBuild`, `overrideWithValue` para `Future/StreamProvider` y `tester.container()`.

### Lo que Riverpod **no** hace

- **No es un framework de navegación**. No reemplaza a `Navigator`, `go_router` ni `auto_route`.
- **No es una base de datos ni un cliente HTTP**. Se integra con repositorios y data sources.
- **No genera UI**. Solo provee estado a la capa de presentación.

---

## Arquitectura

### Capas

Riverpod encaja naturalmente en una arquitectura por capas con dependencias unidireccionales:

```
┌──────────────────────────────────────────────┐
│ Presentación (widgets)                       │
│  ConsumerWidget / Consumer / hooks           │
│  ref.watch / ref.read / ref.listen           │
└───────────────────┬──────────────────────────┘
                    │ observa estado y envía acciones
┌───────────────────▼──────────────────────────┐
│ Estado / Aplicación (providers)              │
│  Notifier, AsyncNotifier, FutureProvider     │
│  lógica de negocio, estado derivado          │
└───────────────────┬──────────────────────────┘
                    │ depende de
┌───────────────────▼──────────────────────────┐
│ Dominio (modelos, entidades, casos de uso)   │
└───────────────────┬──────────────────────────┘
                    │
┌───────────────────▼──────────────────────────┐
│ Datos (repositorios y data sources)          │
│  API REST, Firebase, SQLite, preferencias    │
└──────────────────────────────────────────────┘
```

- La **UI** no conoce APIs ni bases de datos; solo conoce providers.
- Los **providers de estado** orquestan casos de uso y exponen estado a la UI.
- Los **repositorios** se exponen también como providers, lo que permite inyectarlos y mockearlos.
- El flujo es **unidireccional**: la UI llama métodos del notifier → el notifier actualiza el estado → los widgets que observan se reconstruyen.

### Estructura de carpetas recomendada

No hay una estructura impuesta. Una organización **feature-first** suele escalar mejor:

```
lib/
├── main.dart
├── app.dart                    # MaterialApp / GoRouter / ProviderScope
├── core/
│   ├── providers/              # providers transversales (dio, storage, config)
│   └── widgets/
└── features/
    ├── auth/
    │   ├── data/               # repositorio + data sources
    │   ├── domain/             # modelos y casos de uso
    │   ├── application/        # providers / notifiers
    │   └── presentation/       # pantallas y widgets
    └── todos/
        ├── data/
        ├── domain/
        ├── application/
        └── presentation/
```

Alternativa **layer-first** (`data/`, `domain/`, `presentation/` globales) para apps pequeñas o equipos acostumbrados a esa convención. Lo importante es que las dependencias apunten hacia dentro y que los providers no importen widgets.

### Composición del grafo

```dart
// Infraestructura
final dioProvider = Provider<Dio>((ref) => Dio());

// Repositorio
final todoRepositoryProvider = Provider<TodoRepository>((ref) {
  return TodoRepository(ref.watch(dioProvider));
});

// Estado asíncrono derivado
final todosProvider = FutureProvider<List<Todo>>((ref) {
  return ref.watch(todoRepositoryProvider).fetchAll();
});

// Estado derivado síncrono
final pendingTodosProvider = Provider<List<Todo>>((ref) {
  final todos = ref.watch(todosProvider).value ?? const [];
  return todos.where((t) => !t.completed).toList();
});
```

Cada nodo se puede reemplazar sin tocar la UI: en tests se hace `todoRepositoryProvider.overrideWithValue(FakeTodoRepository())`.

### Integración con navegación

Riverpod y la navegación son responsabilidades separadas. El patrón habitual es:

- `go_router` (o `auto_route`) para rutas, deep links y guards.
- Providers para el estado que las rutas necesitan (sesión, permisos, feature flags).
- `refreshListenable` / `ref.listen` para redirigir cuando cambia la autenticación.

```dart
final routerProvider = Provider<GoRouter>((ref) {
  // Listenable que se actualiza cuando cambia la sesión.
  final authChanges = ValueNotifier<bool>(false);
  ref.listen(authControllerProvider, (_, next) {
    authChanges.value = next.hasValue && next.value != null;
  });
  ref.onDispose(authChanges.dispose);

  return GoRouter(
    refreshListenable: authChanges,
    redirect: (context, state) {
      final user = ref.read(authControllerProvider).value;
      final loggedIn = user != null;
      final goingToLogin = state.matchedLocation == '/login';
      if (!loggedIn && !goingToLogin) return '/login';
      if (loggedIn && goingToLogin) return '/';
      return null;
    },
    routes: [...],
  );
});
```

Para estado efímero de una ruta (item seleccionado, formulario a medio llenar) es mejor usar estado local del widget o `flutter_hooks`, no providers globales.

---

## Conceptos

### `ProviderScope`

Debe envolver la app (normalmente en `main.dart`). Crea el `ProviderContainer` raíz y es donde se declaran los `overrides`.

```dart
void main() {
  runApp(
    const ProviderScope(
      child: MyApp(),
    ),
  );
}
```

### Providers

Un provider es una unidad declarativa de estado. Se declaran como variables **top-level `final`** (nunca dentro de clases ni creadas dinámicamente).

| Provider | Uso |
|---|---|
| `Provider<T>` | Valor síncrono, dependencias, estado derivado |
| `FutureProvider<T>` | Operación asíncrona de una sola vez |
| `StreamProvider<T>` | Stream continuo (websocket, Firestore, sensores) |
| `NotifierProvider<N, T>` | Estado síncrono con métodos de mutación |
| `AsyncNotifierProvider<N, T>` | Estado asíncrono con métodos de mutación |
| `StreamNotifierProvider<N, T>` | Stream con métodos de mutación |

> En 3.x, `StateProvider`, `StateNotifierProvider` y `ChangeNotifierProvider` siguen existiendo pero se importan desde `package:flutter_riverpod/legacy.dart` y están desaconsejados. Para código nuevo, usar `Notifier`/`AsyncNotifier`.

#### `Provider` (síncrono)

```dart
final counterProvider = Provider<int>((ref) => 0);

final doubleCounterProvider = Provider<int>((ref) {
  return ref.watch(counterProvider) * 2;
});
```

#### `FutureProvider`

```dart
final userProvider = FutureProvider<User>((ref) async {
  return ref.watch(userRepositoryProvider).fetchCurrentUser();
});
```

#### `StreamProvider`

```dart
final messagesProvider = StreamProvider<List<Message>>((ref) {
  return ref.watch(chatRepositoryProvider).messagesStream();
});
```

#### `Notifier` / `NotifierProvider`

Para estado con lógica de mutación:

```dart
final counterProvider = NotifierProvider<Counter, int>(Counter.new);

class Counter extends Notifier<int> {
  @override
  int build() => 0;

  void increment() => state++;
  void reset() => state = 0;
}
```

#### `AsyncNotifier` / `AsyncNotifierProvider`

```dart
final todosProvider =
    AsyncNotifierProvider<TodosNotifier, List<Todo>>(TodosNotifier.new);

class TodosNotifier extends AsyncNotifier<List<Todo>> {
  @override
  Future<List<Todo>> build() {
    return ref.watch(todoRepositoryProvider).fetchAll();
  }

  Future<void> add(String title) async {
    final repo = ref.read(todoRepositoryProvider);
    final created = await repo.create(title);
    if (!ref.mounted) return;
    state = AsyncData([...state.value ?? const [], created]);
  }
}
```

### `ConsumerWidget` y `Consumer`

Para leer providers desde la UI:

- `ConsumerWidget` / `ConsumerStatefulWidget`: variante de `StatelessWidget`/`StatefulWidget` con `WidgetRef`.
- `Consumer`: cuando solo una parte del árbol necesita reconstruirse.

```dart
class CounterPage extends ConsumerWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    return Text('$count');
  }
}
```

### `Ref`: `watch`, `read`, `listen`

| Método | Cuándo usarlo |
|---|---|
| `ref.watch(p)` | En `build` o en el `build` de un provider. Reconstruye cuando cambia. |
| `ref.read(p)` | En callbacks (`onPressed`, `initState`). Lectura puntual, no reacciona. |
| `ref.listen(p, cb)` | Efectos secundarios ante cambios (snackbar, diálogo, navegación). |
| `ref.invalidate(p)` | Fuerza recálculo en el siguiente uso. |
| `ref.refresh(p)` | Invalida y devuelve el nuevo valor inmediatamente. |

Regla práctica: **`watch` para pintar, `read` para actuar, `listen` para reaccionar**.

### `AsyncValue`

Modela el ciclo de vida de datos asíncronos:

```dart
final todos = ref.watch(todosProvider);

return switch (todos) {
  AsyncData(:final value) => TodoList(value),
  AsyncError(:final error) => ErrorView(error),
  _ => const CircularProgressIndicator(),
};
```

Propiedades útiles: `.value`, `.requireValue`, `.isLoading`, `.isRefreshing`, `.hasError`, `.error`, `.when(...)`, `.whenData(...)`, `.guard(...)`.

En 3.x `AsyncValue` es `sealed`, por lo que el `switch` es exhaustivo y el analizador avisa si falta un caso.

### `family`

Parametriza un provider; cada argumento tiene su propia instancia y cache.

```dart
final todoProvider = FutureProvider.family<Todo, int>((ref, id) {
  return ref.watch(todoRepositoryProvider).fetchById(id);
});

// Uso
final todo = ref.watch(todoProvider(42));
```

### `autoDispose` y `keepAlive`

- Por defecto, cuando un provider deja de tener listeners se destruye (en code generation el default es `autoDispose`).
- `ref.keepAlive()` lo mantiene vivo aunque no tenga consumidores (útil para caches).
- En 3.x se puede escribir `Provider(..., isAutoDispose: true)`; en code generation se usa `@Riverpod(keepAlive: true)` para lo contrario.

### Code generation (recomendado)

Con `riverpod_annotation` + `riverpod_generator` se escribe una función o clase anotada y se genera el provider:

```dart
@riverpod
Future<List<Todo>> todos(Ref ref) async {
  return ref.watch(todoRepositoryProvider).fetchAll();
}
// Genera: todosProvider
```

```dart
@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0;

  void increment() => state++;
}
// Genera: counterProvider y la clase base _$Counter
```

Ventajas: menos boilerplate, nombres consistentes, `autoDispose` por defecto, family y scoping con menos errores, y mejor soporte de `riverpod_lint`. Requiere `build_runner` en desarrollo.

### `ProviderObserver`

Permite instrumentar todos los providers: logs, analytics, tracing, detección de errores.

```dart
class AppObserver extends ProviderObserver {
  @override
  void didUpdateProvider(
    ProviderObserverContext context,
    Object? previousValue,
    Object? newValue,
  ) {
    debugPrint('[${context.provider.name}] $previousValue -> $newValue');
  }

  @override
  void providerDidFail(
    ProviderObserverContext context,
    Object error,
    StackTrace stackTrace,
  ) {
    // En 3.x se puede ignorar ProviderException para no duplicar logs
    if (error is ProviderException) return;
    reportError(error, stackTrace);
  }
}
```

Se registra en `ProviderScope(observers: [AppObserver()])`.

### `overrides` y scoping

Los overrides sustituyen un provider por otro valor/provider en un scope concreto. Sirven para tests, mocks, entornos y multi-tenant.

```dart
runApp(
  ProviderScope(
    overrides: [
      apiBaseUrlProvider.overrideWithValue('https://staging.example.com'),
      todoRepositoryProvider.overrideWithValue(FakeTodoRepository()),
    ],
    child: const MyApp(),
  ),
);
```

### Mutations (experimental, 3.x)

Para efectos secundarios con estados de progreso:

```dart
final addTodoMutation = Mutation<void>();

// En la UI
addTodoMutation.run(ref, (tsx) async {
  await tsx.get(todosProvider.notifier).add('Nueva tarea');
});

// Observar estado
final mutation = ref.watch(addTodoMutation);
switch (mutation) {
  case MutationIdle(): // botón normal
  case MutationPending(): // spinner
  case MutationError(): // reintentar
  case MutationSuccess(): // mensaje de éxito
}
```

### Persistencia offline (experimental, 3.x)

Permite restaurar el estado de un provider desde una base de datos local al reiniciar la app. Riverpod define las interfaces; el almacenamiento lo aporta un paquete como `riverpod_sqflite`.

```dart
@override
FutureOr<List<Todo>> build() async {
  persist(
    ref.watch(storageProvider.future),
    key: 'todos',
    encode: jsonEncode,
    decode: (json) => (jsonDecode(json) as List)
        .map((e) => Todo.fromJson(e as Map<String, Object?>))
        .toList(),
  );

  return fetchTodos();
}
```

---

## Casos de uso

### 1. Datos remotos con cache y refresco

El caso más común: una pantalla carga datos de una API, muestra loading/error, permite pull-to-refresh y conserva el resultado mientras esté en uso.

```dart
final productsProvider = FutureProvider<List<Product>>((ref) {
  return ref.watch(productRepositoryProvider).fetchAll();
});

// Refrescar
onRefresh: () => ref.refresh(productsProvider.future),
```

### 2. Inyección de dependencias

Reemplaza a `get_it` o a un service locator: los repositorios, clientes HTTP, storage y configuración se declaran como providers y se inyectan por el grafo.

```dart
final dioProvider = Provider<Dio>((ref) => Dio(BaseOptions(
  baseUrl: ref.watch(apiBaseUrlProvider),
)));

final authRepositoryProvider = Provider<AuthRepository>((ref) {
  return AuthRepository(ref.watch(dioProvider));
});
```

### 3. Sesión de usuario y autenticación

Un `AsyncNotifier` mantiene la sesión y la UI/navegación reacciona a sus cambios.

```dart
final authControllerProvider =
    AsyncNotifierProvider<AuthController, User?>(AuthController.new);

class AuthController extends AsyncNotifier<User?> {
  @override
  Future<User?> build() async {
    return ref.watch(authRepositoryProvider).restoreSession();
  }

  Future<void> signIn(String email, String password) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(
      () => ref.read(authRepositoryProvider).signIn(email, password),
    );
  }

  Future<void> signOut() async {
    await ref.read(authRepositoryProvider).signOut();
    state = const AsyncData(null);
  }
}
```

### 4. Streams en tiempo real

WebSockets, Firestore, Bluetooth o sensores se modelan con `StreamProvider`/`StreamNotifier`; Riverpod pausa la suscripción cuando la pantalla deja de ser visible.

```dart
final priceTickerProvider = StreamProvider<double>((ref) {
  return ref.watch(marketRepositoryProvider).priceStream('BTC');
});
```

### 5. Paginación e scroll infinito

Un `AsyncNotifier` acumula páginas y expone `hasMore`/`isLoadingMore`.

```dart
final feedProvider =
    AsyncNotifierProvider<FeedNotifier, FeedState>(FeedNotifier.new);

class FeedNotifier extends AsyncNotifier<FeedState> {
  @override
  Future<FeedState> build() async {
    final page = await ref.watch(feedRepositoryProvider).page(0);
    return FeedState(items: page.items, hasMore: page.hasMore);
  }

  Future<void> loadMore() async {
    final current = state.value;
    if (current == null || !current.hasMore || current.loadingMore) return;

    state = AsyncData(current.copyWith(loadingMore: true));
    final next = await ref.read(feedRepositoryProvider).page(current.page + 1);
    if (!ref.mounted) return;
    state = AsyncData(current.append(next));
  }
}
```

### 6. Estado derivado y filtros

Evita duplicar estado: deriva listas filtradas, contadores y totales con `Provider` + `select`.

```dart
final searchQueryProvider = NotifierProvider<SearchQuery, String>(SearchQuery.new);

final filteredProductsProvider = Provider<List<Product>>((ref) {
  final query = ref.watch(searchQueryProvider).toLowerCase();
  final products = ref.watch(productsProvider).value ?? const [];
  if (query.isEmpty) return products;
  return products.where((p) => p.name.toLowerCase().contains(query)).toList();
});
```

### 7. Formularios con envío asíncrono

El estado del formulario puede ser local; el envío se modela con un `AsyncNotifier` o una `Mutation` para mostrar progreso, error y éxito.

### 8. Offline-first

Combinando persistencia (experimental en 3.x), repositorios y providers de conectividad se puede mostrar cache mientras se sincroniza.

### 9. Testing

```dart
test('todos se cargan desde el repositorio', () async {
  final container = ProviderContainer.test(
    overrides: [
      todoRepositoryProvider.overrideWithValue(FakeTodoRepository()),
    ],
  );

  final todos = await container.read(todosProvider.future);
  expect(todos, isNotEmpty);
});
```

### 10. Feature flags y configuración por entorno

Un provider de configuración se sobrescribe por entorno con `ProviderScope(overrides: ...)`, sin condicionales dispersos en el código.

### 11. Scoping multi-tenant / multi-sesión

`ProviderScope` anidado con overrides permite aislar el estado de una sección de la app (por ejemplo, una cuenta o un workspace) y destruirlo al salir.

---

## Recomendaciones

### Diseño de providers

1. **Declarar providers como variables top-level `final`**. Nunca dentro de clases ni creados dinámicamente.
2. **Preferir providers pequeños y componibles** a un store monolítico. La derivación es barata y el cache es por nodo.
3. **Separar responsabilidades**: provider de repositorio (datos) → provider de estado (aplicación) → widget (presentación).
4. **Exponer solo lo necesario**: mantener providers privados (`_miProvider`) si solo se usan dentro de su archivo; `riverpod_lint` ayuda con esto.
5. **No usar providers para estado efímero**: item seleccionado, animaciones, `TextEditingController` o formularios que deben resetearse al volver atrás. Usar estado local o `flutter_hooks`.
6. **No ejecutar efectos secundarios en el `build` de un provider**. Para escrituras (POST, submit) usar métodos de `Notifier`/`AsyncNotifier` o `Mutation`; los providers representan lecturas.
7. **No inicializar providers desde un widget** (`initState` → `ref.read(p).init()`). El provider debe inicializarse solo; si depende de un evento, disparar la acción en el callback que corresponde.

### Consumo en la UI

8. **`watch` en `build`, `read` en callbacks, `listen` para efectos**. Evitar `ref.read` dentro de `build` (no reacciona a cambios).
9. **Usar `select` para limitar reconstrucciones** cuando solo interesa una parte del estado:
   ```dart
   final name = ref.watch(userProvider.select((u) => u.name));
   ```
10. **Usar pattern matching sobre `AsyncValue`** en lugar de `when` anidados; es exhaustivo y más legible.
11. **Manejar loading, error y vacío explícitamente**. `AsyncValue` está pensado para eso.
12. **No mostrar diálogos/snackbars desde `build`**; hacerlo dentro de `ref.listen`.

### Code generation y tooling

13. **Adoptar code generation en proyectos medianos/grandes**: menos errores de family/scoping y nombres consistentes.
14. **Activar `riverpod_lint`** (plugin del analizador) y tratar sus avisos como errores en CI.
15. **Versionar las dependencias de Riverpod de forma compatible**: el runtime va por 3.x (`flutter_riverpod`), mientras que `riverpod_annotation`/`riverpod_generator` usan su propia numeración 4.x y `riverpod_lint` la 3.x. No asumir que todos comparten número de versión; dejar que `pub` resuelva versiones compatibles.
16. **Ejecutar `build_runner` en modo watch** durante desarrollo y regenerar en CI para detectar desincronización.
17. **No editar archivos `.g.dart`**; son artefactos.

### Arquitectura y testing

18. **Definir el grafo de dependencias en un solo lugar** por feature; evitar imports cruzados entre features.
19. **Usar `overrides` para tests y entornos**, en lugar de condicionales dentro de los providers.
20. **Testear providers con `ProviderContainer.test()`** y la UI con `ProviderScope` + `tester.container()`.
21. **Usar `ProviderObserver`** para logging/analytics centralizado, no para lógica de negocio.
22. **Mantener la navegación fuera de Riverpod**: `go_router`/`auto_route` para rutas; providers solo para el estado que las rutas consumen.
23. **Cuidar el ciclo de vida**: comprobar `ref.mounted` tras `await` antes de asignar `state`; usar `ref.onDispose` para cancelar suscripciones y timers.
24. **Documentar el grafo** de providers por feature (quién depende de quién) para facilitar onboarding.

### Anti-patrones frecuentes

| Anti-patrón | Problema | Alternativa |
|---|---|---|
| `ref.read` en `build` | La UI no se actualiza | `ref.watch` |
| Provider creado en una clase | Memory leaks y comportamiento impredecible | Top-level `final` |
| Un provider gigante para toda la app | Rebuilds masivos, difícil testear | Providers pequeños + `select` |
| Guardar estado de formulario global | El botón atrás no restaura el estado previo | Estado local / hooks |
| Hacer POST en el `build` de un provider | Se ejecuta en cada recálculo | Método del notifier / `Mutation` |
| Usar `ref.watch` en un callback | Suscripción fuera de lugar | `ref.read` |
| Ignorar `ProviderException` en 3.x | Se pierde el error original | Inspeccionar `e.exception` |

---

## Limitaciones

### Curva de aprendizaje

- El modelo mental (providers, `ref`, ciclo de vida, `autoDispose`, scoping) es más complejo que `setState` o `provider`.
- Errores comunes (leer en `build`, providers dinámicos, `ref` tras dispose) no siempre son evidentes; los lints ayudan pero no cubren todo.
- La documentación oficial es extensa pero densa, y parte de ella asume experiencia previa con `provider`.

### Code generation

- Añade `build_runner`, archivos generados y un paso de build al flujo de desarrollo/CI.
- Los errores del generador pueden ser difíciles de interpretar.
- Aumenta el tiempo de compilación en proyectos grandes.
- No es obligatorio, pero sin codegen se pierde parte de la seguridad y comodidad (family/scoping, nombres).

### Navegación

- **No incluye navegación**. Hay que integrar `go_router`, `auto_route` o `Navigator` manualmente.
- Sincronizar el estado de autenticación con redirecciones requiere código adicional (`refreshListenable`, `ref.listen`).
- El estado asociado a una ruta no se limpia automáticamente si se guarda en un provider global.

### Ciclo de vida y memoria

- Un provider global con `keepAlive` o con listeners permanentes puede retener estado y recursos indefinidamente.
- `autoDispose` mal entendido puede provocar recálculos o pérdida de estado inesperados (por ejemplo, al navegar).
- En 3.x los listeners de widgets no visibles se pausan: si se asume que un stream sigue activo en segundo plano, hay que revisarlo.

### Semántica y breaking changes

- En 3.x todos los providers filtran notificaciones con `==`; clases sin `==` o streams con objetos mutables pueden comportarse distinto que en 2.x.
- Los errores de lectura se envuelven en `ProviderException`, lo que puede romper `try/catch` existentes.
- `StateNotifierProvider`, `StateProvider` y `ChangeNotifierProvider` están en `legacy.dart`; migrar código viejo requiere trabajo.
- El propio changelog de 3.0 advierte que es una versión de transición y que una 4.0 podría llegar pronto, con nuevos cambios de API.

### Funcionalidades experimentales

- `Mutations` y `offline persistence` están marcadas como experimentales: su API puede cambiar sin subida de versión mayor.
- La persistencia offline solo define interfaces; hay que elegir e integrar un almacenamiento (`riverpod_sqflite`, etc.).
- No hay una solución "baterías incluidas" para sincronización offline compleja (conflictos, colas, etc.).

### Ecosistema y gobierno

- Proyecto mantenido principalmente por un autor y la comunidad; no es un producto de Google (a diferencia de Flutter/Bloc).
- Aunque es muy popular, algunas integraciones de terceros siguen asumiendo `provider` o `BLoC`.
- El ecosistema de ejemplos/tutoriales está mezclado entre 1.x, 2.x y 3.x, lo que genera confusión.

### Cuándo **no** usarlo

- Apps muy pequeñas o prototipos donde `setState`/`ValueNotifier` bastan.
- Equipos sin tiempo para adoptar codegen y lints, o con fuerte inversión existente en BLoC.
- Proyectos donde se necesita una arquitectura "oficial" con convenciones muy prescriptivas (BLoC ofrece más estructura de facto).
- Casos donde el estado es casi todo local y efímero.

---

## Comparaciones

### Resumen

| Criterio | Riverpod | Provider | BLoC | GetX |
|---|---|---|---|---|
| Paradigma | Providers reactivos + DI | `InheritedWidget` + `ChangeNotifier` | Streams/eventos + estados | Todo-en-uno (estado, DI, rutas) |
| Boilerplate | Bajo con codegen; medio sin él | Bajo | Alto (eventos, estados, blocs) | Muy bajo |
| Seguridad en compilación | Alta (con codegen + lints) | Media | Alta | Baja |
| Async nativo | Sí (`AsyncValue`) | Manual | Sí (con `Bloc`/`Cubit`) | Manual/extensiones |
| Testabilidad | Muy alta (`ProviderContainer`) | Alta | Muy alta | Media |
| Curva de aprendizaje | Media-alta | Baja | Alta | Baja |
| Cache/autoDispose | Integrado | Manual | Manual | Manual |
| DI | Integrada | Limitada | Manual (`get_it`) | Integrada |
| Navegación | No incluida | No incluida | No incluida | Incluida |
| Escalabilidad | Alta | Media | Alta | Media |
| Mantenimiento | Activo (3.x) | Estable, simple | Muy activo | Activo, controvertido |
| Ideal para | Apps medianas/grandes | Apps pequeñas/medianas | Apps grandes con equipos | Prototipos/proyectos pequeños |

### Riverpod vs Provider

- **Provider** es más simple y fácil de aprender; usa `InheritedWidget` y `ChangeNotifier`, y depende del `BuildContext`.
- **Riverpod** nació como su sucesor conceptual: elimina la dependencia del contexto, añade cache, `autoDispose`, familias, scoping, asincronía nativa y mejor testeo.
- Migrar de Provider a Riverpod es habitual; Riverpod ofrece una guía específica (`docs/from_provider`).
- Si la app ya funciona con Provider y es pequeña, migrar puede no aportar suficiente valor.

### Riverpod vs BLoC

- **BLoC** impone un flujo muy estructurado (evento → bloc → estado) y es excelente para equipos grandes y lógica compleja; su verbosidad es mayor.
- **Riverpod** es más conciso y flexible, con mejor manejo de asincronía y DI; no impone eventos.
- BLoC tiene el respaldo de Google y una convención muy extendida; Riverpod tiene una comunidad muy activa y una API más ergonómica.
- Se pueden combinar (BLoC para lógica compleja y Riverpod para DI/cache), aunque suele ser innecesario.

### Riverpod vs GetX

- **GetX** ofrece estado, rutas, DI, traducciones y utilidades en un solo paquete, con muy poco boilerplate.
- Su estilo "mágico" (globales, `Get.put`, `Get.find`) y su acoplamiento dificultan el testeo y la trazabilidad.
- **Riverpod** es más explícito, tipado y testeable; requiere más configuración inicial.
- GetX es popular para prototipos y apps pequeñas; Riverpod escala mejor en equipos y codebases grandes.

### Riverpod vs setState / InheritedWidget

- `setState` es suficiente para estado local de un widget.
- `InheritedWidget` es la base de Provider/Riverpod; usarlo directamente es verboso.
- Riverpod aporta cache, composición, asincronía y DI sin escribir infraestructura propia.

### Riverpod vs MobX / Redux

- **MobX** usa observables y reacciones; es muy conciso pero introduce "magia" y depende de codegen.
- **Redux** impone un store único, acciones y reducers; muy predecible pero verboso y con mucho boilerplate.
- **Riverpod** se sitúa en un punto medio: explícito, tipado, reactivo y con menos ceremonia que Redux.

### Riverpod vs `flutter_hooks`

- No compiten: `flutter_hooks` gestiona estado local y efectos en widgets; Riverpod gestiona estado compartido.
- Se usan juntos con `hooks_riverpod` (`HookConsumerWidget`).

---

## Instalación y primer ejemplo

### Dependencias

```yaml
dependencies:
  flutter_riverpod: ^3.5.0
  riverpod_annotation: ^4.0.8

dev_dependencies:
  riverpod_generator: ^4.0.10
  riverpod_lint: ^3.2.0
  build_runner: ^2.4.0
```

> Las versiones son las publicadas al momento de escribir este documento. `flutter_riverpod` y `riverpod_lint` van por 3.x, mientras que `riverpod_annotation`/`riverpod_generator` van por 4.x aunque generan código para Riverpod 3.x. Usar `flutter pub add`/`flutter pub upgrade` para obtener combinaciones compatibles en lugar de fijar versiones a mano.

### `analysis_options.yaml`

`riverpod_lint` se instala como plugin del analizador (ya no requiere `custom_lint`):

```yaml
plugins:
  riverpod_lint: ^3.2.0
```

### `main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  runApp(const ProviderScope(child: MyApp()));
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: CounterPage());
  }
}
```

### Contador con code generation

```dart
// counter.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'counter.g.dart';

@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0;

  void increment() => state++;
}
```

Generar:

```bash
dart run build_runner watch -d
```

UI:

```dart
class CounterPage extends ConsumerWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Riverpod')),
      body: Center(child: Text('$count', style: const TextStyle(fontSize: 48))),
      floatingActionButton: FloatingActionButton(
        onPressed: () => ref.read(counterProvider.notifier).increment(),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

---

## Migración desde 2.x

Cambios que más impactan al migrar:

1. **`Ref` único**: reemplazar `FutureProviderRef`, `AutoDisposeRef`, etc. por `Ref`.
2. **`Notifier` unificado**: `AutoDisposeNotifier`/`FamilyNotifier` → `Notifier`.
3. **Legacy**: mover `StateProvider`, `StateNotifierProvider` y `ChangeNotifierProvider` a `package:flutter_riverpod/legacy.dart`, o migrar a `Notifier`.
4. **`AsyncValue`**: `valueOrNull` → `value`; ahora es `sealed` y se puede usar `switch`.
5. **Errores**: las lecturas que fallan lanzan `ProviderException`; ajustar `try/catch`.
6. **`==`**: todos los providers filtran con `==`; revisar streams y clases mutables.
7. **Ciclo de vida**: ya no se puede usar un `Ref`/`Notifier` después de `dispose`; usar `ref.mounted`.
8. **Tests**: `createContainer` → `ProviderContainer.test()`.

Guía oficial: https://riverpod.dev/docs/3.0_migration

---

## Referencias

### Documentación oficial

- Introducción: https://riverpod.dev/docs/introduction/getting_started
- Providers: https://riverpod.dev/docs/concepts2/providers
- Consumers: https://riverpod.dev/docs/concepts2/consumers
- Refs: https://riverpod.dev/docs/concepts2/refs
- AutoDispose: https://riverpod.dev/docs/concepts2/auto_dispose
- Family: https://riverpod.dev/docs/concepts2/family
- Mutations: https://riverpod.dev/docs/concepts2/mutations
- Persistencia offline: https://riverpod.dev/docs/concepts2/offline
- Reintento automático: https://riverpod.dev/docs/concepts2/retry
- Overrides: https://riverpod.dev/docs/concepts2/overrides
- Scoping: https://riverpod.dev/docs/concepts2/scoping
- Testing: https://riverpod.dev/docs/how_to/testing
- `select` y rebuilds: https://riverpod.dev/docs/how_to/select
- DO/DON'T: https://riverpod.dev/docs/root/do_dont
- Novedades 3.0: https://riverpod.dev/docs/whats_new
- Migración 2.x → 3.x: https://riverpod.dev/docs/3.0_migration

### Paquetes

- `flutter_riverpod`: https://pub.dev/packages/flutter_riverpod
- `riverpod_annotation`: https://pub.dev/packages/riverpod_annotation
- `riverpod_generator`: https://pub.dev/packages/riverpod_generator
- `riverpod_lint`: https://pub.dev/packages/riverpod_lint
- `riverpod_sqflite`: https://pub.dev/packages/riverpod_sqflite

### Ejemplos y comunidad

- Ejemplos oficiales: https://github.com/rrousselGit/riverpod/tree/master/examples
- Ejemplo de terceros (dummymart): https://github.com/dhafinrayhan/dummymart
- Discord: https://discord.gg/GSt793j6eT
- Stack Overflow: https://stackoverflow.com/questions/tagged/riverpod

### Documentos relacionados en este repositorio

- `mobile/Flutter/Architecture.md` — BLoC y Repository Pattern.
- `mobile/Flutter/Flutter.md` — navegación, state management y widgets.
