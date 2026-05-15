<p align="center">
  МИНИСТЕРСТВО НАУКИ И ВЫСШЕГО ОБРАЗОВАНИЯ РОССИЙСКОЙ ФЕДЕРАЦИИ ФЕДЕРАЛЬНОЕ<br>
  ГОСУДАРСТВЕННОЕ БЮДЖЕТНОЕ ОБРАЗОВАТЕЛЬНОЕ УЧРЕЖДЕНИЕ ВЫСШЕГО ОБРАЗОВАНИЯ<br>
  «САХАЛИНСКИЙ ГОСУДАРСТВЕННЫЙ УНИВЕРСИТЕТ»
</p>

<br><br><br>

<p align="center">
  Институт естественных наук и техносферной безопасности<br>
  Кафедра информатики<br>
  Подковыров Алексей Игоревич
</p>

<br><br><br>

<p align="center">
  Лабораторная работа №9<br>
  «Сохранение настроек темы. Тёмная/светлая тема в Compose».<br>
  01.03.02 Прикладная математика и информатика
</p>

<br><br><br><br><br><br><br><br><br><br>

<p align="right">
  Научный руководитель<br>
  Соболев Евгений Игоревич
</p>

<br><br><br><br>

<p align="center">
  г. Южно-Сахалинск<br>
  2026 г.
</p>

---

## Цель работы

Изучить механизмы смены и сохранения темы приложения в Jetpack Compose, научиться использовать DataStore/SharedPreferences для хранения пользовательских настроек, реализовать переключение между тёмной и светлой темами.

---

## Листинг файла `Color.kt`

```kotlin
package com.example.themeswitcherapp.ui.theme

import androidx.compose.ui.graphics.Color
import androidx.compose.material3.*

// Светлая тема
val LightColors = lightColorScheme(
    primary = Color(0xFF006C4C),
    onPrimary = Color(0xFFFFFFFF),
    primaryContainer = Color(0xFF89F8C7),
    onPrimaryContainer = Color(0xFF002114),
    secondary = Color(0xFF4D635A),
    onSecondary = Color(0xFFFFFFFF),
    secondaryContainer = Color(0xFFCFE9DD),
    onSecondaryContainer = Color(0xFF0A1F19),
    tertiary = Color(0xFF3A637A),
    onTertiary = Color(0xFFFFFFFF),
    tertiaryContainer = Color(0xFFC1E8FF),
    onTertiaryContainer = Color(0xFF001E2C),
    background = Color(0xFFF4FBF5),
    onBackground = Color(0xFF161D1A),
    surface = Color(0xFFF4FBF5),
    onSurface = Color(0xFF161D1A)
)

// Тёмная тема
val DarkColors = darkColorScheme(
    primary = Color(0xFF6CDBB0),
    onPrimary = Color(0xFF003825),
    primaryContainer = Color(0xFF005239),
    onPrimaryContainer = Color(0xFF89F8C7),
    secondary = Color(0xFFB3CCC1),
    onSecondary = Color(0xFF1F352D),
    secondaryContainer = Color(0xFF354B43),
    onSecondaryContainer = Color(0xFFCFE9DD),
    tertiary = Color(0xFF9DC9E5),
    onTertiary = Color(0xFF003549),
    tertiaryContainer = Color(0xFF1F4B63),
    onTertiaryContainer = Color(0xFFC1E8FF),
    background = Color(0xFF161D1A),
    onBackground = Color(0xFFE1E3DF),
    surface = Color(0xFF161D1A),
    onSurface = Color(0xFFE1E3DF)
)
```

---

## Листинг файла `Theme.kt`

```kotlin
package com.example.themeswitcherapp.ui.theme

import android.app.Activity
import android.os.Build
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.runtime.SideEffect
import androidx.compose.ui.graphics.toArgb
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalView
import androidx.core.view.WindowCompat
import androidx.lifecycle.viewmodel.compose.viewModel

@Composable
fun ThemeSwitcherTheme(
    viewModel: ThemeViewModel = viewModel(),
    content: @Composable () -> Unit
) {
    val context = LocalContext.current
    val isDarkTheme by viewModel.isDarkTheme.collectAsState()

    // Динамические цвета доступны на Android 12+
    val colorScheme = when {
        Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            if (isDarkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        isDarkTheme -> DarkColors
        else -> LightColors
    }

    val view = LocalView.current
    if (!view.isInEditMode) {
        SideEffect {
            val window = (view.context as Activity).window
            window.statusBarColor = colorScheme.primary.toArgb()
            WindowCompat.getInsetsController(window, view).isAppearanceLightStatusBars = !isDarkTheme
        }
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography(),
        content = content
    )
}
```

---

## Листинг файла `SettingsManager.kt`

```kotlin
package com.example.themeswitcherapp.data

import android.content.Context
import androidx.datastore.preferences.core.booleanPreferencesKey
import androidx.datastore.preferences.core.edit
import androidx.datastore.preferences.preferencesDataStore
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

val Context.dataStore by preferencesDataStore(name = "settings")

class SettingsManager(private val context: Context) {

    companion object {
        val DARK_MODE_KEY = booleanPreferencesKey("dark_mode")
    }

    val isDarkMode: Flow<Boolean> = context.dataStore.data
        .map { preferences ->
            preferences[DARK_MODE_KEY] ?: false // по умолчанию светлая тема
        }

    suspend fun saveDarkMode(enabled: Boolean) {
        context.dataStore.edit { preferences ->
            preferences[DARK_MODE_KEY] = enabled
        }
    }
}
```

---

## Листинг файла `ThemeViewModel.kt`

```kotlin
package com.example.themeswitcherapp.ui.theme

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.themeswitcherapp.data.SettingsManager
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch

class ThemeViewModel(
    private val settingsManager: SettingsManager
) : ViewModel() {

    val isDarkTheme: StateFlow<Boolean> = settingsManager.isDarkMode
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = false
        )

    fun toggleTheme() {
        viewModelScope.launch {
            val currentValue = isDarkTheme.value
            settingsManager.saveDarkMode(!currentValue)
        }
    }
}
```

---

## Листинг файла `MainActivity.kt`

```kotlin
package com.example.themeswitcherapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.themeswitcherapp.data.SettingsManager
import com.example.themeswitcherapp.ui.theme.ThemeSwitcherTheme
import com.example.themeswitcherapp.ui.theme.ThemeViewModel
import com.example.themeswitcherapp.ui.theme.ThemeViewModelFactory

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Инициализация SettingsManager
        val settingsManager = SettingsManager(this)

        setContent {
            ThemeSwitcherTheme(
                viewModel = viewModel(factory = ThemeViewModelFactory(settingsManager))
            ) {
                // Перемещение между главным экраном и настройками
                var showSettings by remember { mutableStateOf(false) }

                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    if (showSettings) {
                        SettingsScreen(
                            viewModel = viewModel(factory = ThemeViewModelFactory(settingsManager)),
                            onBackClick = { showSettings = false }
                        )
                    } else {
                        ThemeScreen(
                            viewModel = viewModel(factory = ThemeViewModelFactory(settingsManager)),
                            onSettingsClick = { showSettings = true }
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun ThemeScreen(
    viewModel: ThemeViewModel = viewModel(),
    onSettingsClick: () -> Unit
) {
    val isDarkTheme by viewModel.isDarkTheme.collectAsState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text(
            text = "Текущая тема: ${if (isDarkTheme) "Тёмная" else "Светлая"}",
            style = MaterialTheme.typography.headlineMedium
        )

        Spacer(modifier = Modifier.height(24.dp))

        Button(
            onClick = onSettingsClick
        ) {
            Text("Настройки темы")
        }

        Spacer(modifier = Modifier.height(32.dp))

        Card(
            modifier = Modifier.fillMaxWidth(),
            elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
        ) {
            Column(
                modifier = Modifier.padding(16.dp)
            ) {
                Text(
                    text = "Пример карточки",
                    style = MaterialTheme.typography.titleLarge
                )
                Text(
                    text = "Это демонстрация того, как тема влияет на цвета компонентов. " +
                            "Primary цвет: ${MaterialTheme.colorScheme.primary}",
                    style = MaterialTheme.typography.bodyMedium
                )
            }
        }

        Spacer(modifier = Modifier.height(24.dp))

        Row(
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Button(
                onClick = { },
                colors = ButtonDefaults.buttonColors(
                    containerColor = MaterialTheme.colorScheme.secondary
                )
            ) {
                Text("Кнопка 1")
            }

            OutlinedButton(
                onClick = { }
            ) {
                Text("Кнопка 2")
            }
        }
    }
}

@Composable
fun SettingsScreen(
    viewModel: ThemeViewModel = viewModel(),
    onBackClick: () -> Unit
) {
    val isDarkTheme by viewModel.isDarkTheme.collectAsState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        // "Настройки" и "Назад"
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text(
                text = "Настройки",
                style = MaterialTheme.typography.headlineLarge
            )

            Button(onClick = onBackClick) {
                Text("Назад")
            }
        }

        // "Внешний вид"
        Card(
            modifier = Modifier.fillMaxWidth(),
            elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
        ) {
            Column(
                modifier = Modifier.padding(16.dp)
            ) {
                Text(
                    text = "Внешний вид",
                    style = MaterialTheme.typography.titleLarge
                )

                Spacer(modifier = Modifier.height(16.dp))

                Row(
                    modifier = Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.SpaceBetween,
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Text(
                        text = "Тёмная тема",
                        style = MaterialTheme.typography.bodyLarge
                    )
                    Switch(
                        checked = isDarkTheme,
                        onCheckedChange = { viewModel.toggleTheme() }
                    )
                }
            }
        }

        // "Предпросмотр темы"
        Card(
            modifier = Modifier.fillMaxWidth(),
            elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
        ) {
            Column(
                modifier = Modifier.padding(16.dp)
            ) {
                Text(
                    text = "Предпросмотр темы",
                    style = MaterialTheme.typography.titleLarge
                )

                Spacer(modifier = Modifier.height(16.dp))

                // "Пример текста"
                Text(
                    text = "Пример текста",
                    style = MaterialTheme.typography.titleMedium
                )

                Spacer(modifier = Modifier.height(4.dp))

                Text(
                    text = "Это пример того, как будут выглядеть компоненты в выбранной теме",
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.7f)
                )

                Spacer(modifier = Modifier.height(16.dp))

                HorizontalDivider()

                Spacer(modifier = Modifier.height(16.dp))

                // "Пример кнопки"
                Text(
                    text = "Пример кнопки",
                    style = MaterialTheme.typography.titleMedium
                )

                Spacer(modifier = Modifier.height(8.dp))

                Button(
                    onClick = { },
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("Кнопка с альтернативным цветом")
                }

                Spacer(modifier = Modifier.height(16.dp))

                HorizontalDivider()

                Spacer(modifier = Modifier.height(16.dp))

                // "Пример карточки"
                Text(
                    text = "Пример карточки",
                    style = MaterialTheme.typography.titleMedium
                )

                Spacer(modifier = Modifier.height(8.dp))

                Card(
                    modifier = Modifier.fillMaxWidth(),
                    colors = CardDefaults.cardColors(
                        containerColor = MaterialTheme.colorScheme.secondaryContainer
                    )
                ) {
                    Text(
                        text = "Карточка с альтернативным цветом",
                        modifier = Modifier.padding(12.dp),
                        style = MaterialTheme.typography.bodyMedium,
                        color = MaterialTheme.colorScheme.onSecondaryContainer
                    )
                }
            }
        }
    }
}
```

---

## Скриншоты приложения

### Главный экран приложения в светлой теме

![Главный экран в светлой теме](<Снимок экрана 2026-05-15 164813.png>)

### Экран настроек приложения в светлой теме

![Настройки в светлой теме](<Снимок экрана 2026-05-15 164856.png>)

### Экран настроек приложения в тёмной теме

![Главный экран в тёмной теме](<Снимок экрана 2026-05-15 164948.png>)

### Главный экран приложения в тёмной теме

![Настойки в тёмной теме](<Снимок экрана 2026-05-15 165019.png>)

---

## Ответы на контрольные вопросы

**1. Как в Compose определить, какая тема активна в данный момент (тёмная/светлая)?**

В Compose активная тема определяется через реактивный поток данных, хранящийся в `ViewModel`. В данной работе используется `StateFlow<Boolean>` в классе `ThemeViewModel`, который получает значение из `SettingsManager`. 

В композиции состояние собирается через:

```kotlin
val isDarkTheme by viewModel.isDarkTheme.collectAsState()
```

Также для определения системной темы можно использовать функцию `isSystemInDarkTheme()` из пакета `androidx.compose.foundation`,

<br>

**2. Что такое `MaterialTheme.colorScheme` и какие основные цвета он содержит?**

`MaterialTheme.colorScheme` - это набор цветовых атрибутов, определяющих цветовую палитру всего приложения в соответствии с Material Design 3.

Основные цвета:

|Цвет                  |Характеристика                                      |
|----------------------|----------------------------------------------------|
|**primary**           |Основной цвет приложения (кнопки, активные элементы)|
|**onPrimary**         |Цвет текста/иконок на primary фоне                  |
|**primaryContainer**  |Контейнер для primary элементов                     |
|**onPrimaryContainer**|Цвет текста на primaryContainer                     |
|**secondary**         |Второстепенный цвет                                 |
|**onSecondary**       |Цвет текста на secondary фоне                       |
|**secondaryContainer**|Контейнер для secondary элементов                   |
|**background**        |Фоновый цвет экрана                                 |
|**onBackground**      |Цвет текста на background                           |
|**surface**           |Цвет поверхностей (карточки, панели)                |
|**onSurface**         |Цвет текста на surface                              |
|**error**             |Цвет ошибок                                         |
|**onError**           |Цвет текста на error фоне                           |

*Пример установки второстепенного цвета для карточки из кода:*

```kotlin
Card(
    colors = CardDefaults.cardColors(
        containerColor = MaterialTheme.colorScheme.secondaryContainer
    )
)
```

<br>

**3. Как сохранить выбор темы пользователя между сессиями работы приложения?**

Для сохранения настройки используется `DataStore` - современная замена SharedPreferences с поддержкой корутин и потоков данных:

1. Создаётся хранилище через делегат: `val Context.dataStore by preferencesDataStore(name = "settings")`

2. Определяется ключ: `booleanPreferencesKey("dark_mode")`

3. Чтение: `Flow<Boolean>` через `context.dataStore.data.map`

4. Запись: `suspend fun saveDarkMode()` через `context.dataStore.edit`

5. В `ViewModel` поток преобразуется в `StateFlo`w с помощью `stateIn()`, чтобы интерфейс мог реактивно обновляться.

Благодаря этому выбор темы сохраняется после перезапуска приложения и даже после перезагрузки устройства.

<br>

**4. В чём разница между `isSystemInDarkTheme()` и сохранённым пользовательским выбором?**

Разницам между `isSystemInDarkTheme()` и сохранённым пользовательским выбором заключается в следующем:

|Характеристика          |`isSystemInDarkTheme()`                          |Сохранённый пользовательский выбор                  |
|------------------------|-------------------------------------------------|----------------------------------------------------|
|**Источник**            |Системные настройки устройства                   |Локальное хранилище приложения                      |
|**Изменение**           |Меняется когда пользователь меняет тему в системе|Меняется когда пользователь меняет тему в приложении|
|**Сохранение**          |Не сохраняется в приложении                      |Сохраняется между сессиями в `DataStore`            |
|**Гибкость**            |Нет контроля со стороны приложения               |Пользователь может переопределить системную тему    |
|**Пример использования**|Для темы "Системная" цвет                        |Для пользовательского выбора "Светлая/Тёмная" тема  |


<br>

**5. Что такое динамические цвета (dynamic color) и на каких версиях Android они доступны?**

Динамические цвета - это функция Android 12+, которая автоматически генерирует цветовую палитру приложения на основе обоев пользователя.

* Доступны на Android 12+ (API 31+) через функции:

    ```kotlin
    dynamicLightColorScheme(context)
    dynamicDarkColorScheme(context)
    ```

* На устройствах с версией Android 11 и ниже приложение использует заранее определённые цвета из `Color.kt`.

*Пример из файла `Theme.kt`:*

```kotlin
// Динамические цвета доступны на Android 12+
    val colorScheme = when {
        Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            if (isDarkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        isDarkTheme -> DarkColors
        else -> LightColors
    }
```

Динамические цвета задают единый стиль приложения и системы, обеспечивая персонализированный и гармоничный интерфейс.

---

## Вывод

В ходе выполнения лабораторной работы №9 изучил механизмы смены и сохранения темы приложения в Compose, а также работу с DataStore для хранения пользовательских настроек.

Выполняя задание, создал класс `SettingsManager.kt`, где реализовал хранение выбора темы (светлая/тёмная) с помощью DataStore. В файле `Theme.kt` создал обертку `ThemeSwitcherTheme`, которая динамически выбирает цветовую схему (`LightColors` / `DarkColors`). Также добавил поддержку динамических цветов для Android 12+.

В файле `ThemeViewModel.kt` вынес логику управления темой, используя `StateFlow` для хранения состояния. Создал фабрику `ThemeViewModelFactory.kt` для передачи зависимости `SettingsManager` в ViewModel.

В файле `MainActivity.kt` организовал навигацию между главным экраном и экраном настроек. На главном экране отображается текущая тема и примеры компонентов. На экране настроек реализовал переключатель `Switch` для изменения темы.

Кроме того, выполнено индивидуальное задание №3 – добавлен предварительный просмотр темы в настройках, показывающий примеры компонентов (текст, кнопка, карточка) в выбранной теме.

Результат работы **успешно** протестирован на эмуляторе.