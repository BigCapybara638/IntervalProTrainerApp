# IntervalProTrainer

Интервальный таймер для Android. У тренировки есть **3 параметра времени** — длительность работы, длительность отдыха и число рабочих циклов. Сервис ведёт отсчёт и передаёт экрану текущую фазу и прогресс.

## Как устроен цикл

Для трёх рабочих интервалов последовательность выглядит так:

```text
Работа 1 → Отдых → Работа 2 → Отдых → Работа 3
```

После последнего рабочего интервала отдых пропускается. Для `n` циклов сервис выполняет `2 × n − 1` фаз.

| Компонент | Ответственность |
| --- | --- |
| [TrainingItem.kt](app/src/main/java/com/example/intervalprotrainerapp/domain/models/TrainingItem.kt) | Параметры тренировки и значения по умолчанию |
| [TimerService.kt](app/src/main/java/com/example/intervalprotrainerapp/service/TimerService.kt) | Запуск foreground service, уведомление, переключение между `WORK` и `RELAX` |
| [TrainingFragment.kt](app/src/main/java/com/example/intervalprotrainerapp/ui/training/TrainingFragment.kt) | Обновление экрана при смене фазы |
| [CustomProgressBarView.kt](app/src/main/java/com/example/intervalprotrainerapp/ui/customviews/CustomProgressBarView.kt) | Отрисовка прогресса |

**Проверка.** Запустите тренировку с двумя циклами и сверните приложение. Проверьте уведомление, вернитесь на экран и проследите за переходом от отдыха ко второму рабочему интервалу.

## Запуск на Android

Откройте корень проекта в Android Studio с JDK 17 и Android SDK 36. Выберите модуль `app` и устройство с Android 7.0 (API 24) или новее. [Конфигурация сборки](app/build.gradle.kts).

Сборка debug APK из корня проекта в Windows:

```powershell
.\gradlew.bat :app:assembleDebug
```

В macOS и Linux используйте `sh gradlew :app:assembleDebug`.
