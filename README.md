# Wabi Cam — этап 1 (Core Image)

## Сборка без Mac
1. Замените `yourname` в `PRODUCT_BUNDLE_IDENTIFIER` (файл `project.yml`) на свой ник.
2. Создайте **публичный** репозиторий на GitHub и загрузите в него всё содержимое папки (включая скрытую `.github`).
3. GitHub → Actions → «Build IPA (unsigned)» → Run workflow.
4. После зелёной сборки скачайте артефакт `WabiCam-ipa` → внутри `WabiCam.ipa`.
5. Установите через Sideloadly (Windows) со своим Apple ID. На iPhone включите Режим разработчика.
Если сборка упала — откройте шаг «Show compiler errors» и пришлите строки с `error:`.

## Как добавить пресет
Допишите `Preset(...)` в `Features/Presets/PresetLibrary.swift`, указав `compatibleCameraID`.
Порядок параметров — как в `Preset.swift`. Пресет появится только у выбранной камеры.

## Как добавить LUT
Положите `.cube` (33³) в `WabiCam/Resources/LUTs/` и впишите имя без расширения в `lutResourceName`.

## Как добавить камеру
Новый `case` в `CameraID` (имя, формат кадра, справочная подпись) и пресеты с этим `compatibleCameraID`.

## Этап 2 (Metal-ядра)
Файл `Core/FilterKernels.metal` с `CIColorKernel` (зерно) и `CIWarpKernel` (fisheye).
В `project.yml` для таргета добавятся флаги:
  OTHER_METAL_FLAGS: -fcikernel
  MTLLINKER_FLAGS: -cikernel
`MetalGrainRenderer` встанет в `FilterPipeline` вместо `FallbackGrainRenderer`, если библиотека загрузилась.
