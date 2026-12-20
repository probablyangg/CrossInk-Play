# crossplay update: v1.16.5

Status: **needs_adaptation**

Imported baseline: `v1.14.2` (`0a1d17f41e1605d3b033d4327c81b3bcfb2ca2ab`).
Candidate: [v1.16.5](https://github.com/ma-r-s/crossplay/releases/tag/v1.16.5) (`4e5e93b58907ad377266095d335ddf8e60c7210f`).

[Upstream comparison](https://github.com/ma-r-s/crossplay/compare/0a1d17f41e1605d3b033d4327c81b3bcfb2ca2ab...4e5e93b58907ad377266095d335ddf8e60c7210f)

**Report only: this PR does not contain an applied firmware update.**
The imported baseline is unchanged. Resolve the items below before treating this as an update.

## Needs adaptation

- `"New games need registration, dependency and save-format review before import."`
- `"Upstream runtime or dependency changes require compatibility review: freeink-sdk, lib/GfxRenderer/Bitmap.cpp, lib/GfxRenderer/Bitmap.h, lib/GfxRenderer/FontCacheManager.cpp, lib/GfxRenderer/FontCacheManager.h, lib/GfxRenderer/FontVariantProvider.h, lib/GfxRenderer/GfxRenderer.cpp, lib/GfxRenderer/GfxRenderer.h, lib/hal/HalStorage.cpp, lib/hal/HalStorage.h, platformio.ini, src/MappedInputManager.cpp, src/MappedInputManager.h, src/activities/Activity.h, src/activities/ActivityManager.cpp, src/activities/ActivityManager.h, src/activities/ActivityResult.h, src/main.cpp"`
- `"Unmapped shared game-layer files need review: src/apps_local/ClockFloor.cpp, src/apps_local/ClockFloor.h"`

## New upstream games

- `"TRAIN TRACKS"`

## Imported paths

- `"src/apps_local/LICENSE.CrossPlay"`
- `"src/apps_local/THIRD-PARTY-NOTICES.CrossPlay.md"`
- `"host-tests-play/go/test_go.cpp"`
- `"host-tests-play/link/run.sh"`
- `"src/apps_local/Shelf.cpp"`
- `"src/apps_local/battleship/BattleshipActivity.cpp"`
- `"src/apps_local/connections/ConnectionsActivity.cpp"`
- `"src/apps_local/connections/ConnectionsScreens.cpp"`
- `"src/apps_local/forehead/ForeheadScreens.cpp"`
- `"src/apps_local/go/GoCore.cpp"`
- `"src/apps_local/go/GoCore.h"`
- `"src/apps_local/go/GoScreens.cpp"`
- `"src/apps_local/go/michi/MichiBridge.c"`
- `"src/apps_local/go/michi/MichiShim.c"`
- `"src/apps_local/go/michi/README.md"`
- `"src/apps_local/go/michi/board.h"`
- `"src/apps_local/go/michi/board_util.c"`
- `"src/apps_local/go/michi/michi.h"`
- `"src/apps_local/go/michi/patterns.c"`
- `"src/apps_local/hearts/HeartsActivity.cpp"`
- `"src/apps_local/hearts/HeartsActivity.h"`
- `"src/apps_local/hearts/HeartsScreens.cpp"`
- `"src/apps_local/hex/HexScreens.cpp"`
- `"src/apps_local/knucklebones/KnucklebonesScreens.cpp"`
- `"src/apps_local/link/LinkPlay.h"`
- `"src/apps_local/solitaire/SolitaireActivity.cpp"`
- `"src/apps_local/solitaire/SolitaireActivity.h"`
- `"src/apps_local/solitaire/SolitaireScreens.cpp"`
- `"src/apps_local/solitaire/SolitaireScreens.h"`
- `"src/apps_local/sudoku/SudokuScreens.cpp"`
- `"src/apps_local/sudoku/SudokuScreens.h"`
- `"src/apps_local/toybattle/ToyBattleActivity.cpp"`
- `"src/apps_local/toybattle/ToyBattleActivity.h"`
- `"src/apps_local/toybattle/ToyBattleBrain.cpp"`
- `"src/apps_local/toybattle/ToyBattleMenus.cpp"`
- `"src/apps_local/toybattle/ToyBattleScreens.cpp"`
- `"src/apps_local/ui/ToyboxFonts.cpp"`
- `"src/apps_local/ui/ToyboxFonts.h"`
- `"src/apps_local/ui/ToyboxIcons.h"`
- `"src/apps_local/ui/ToyboxInk.h"`
- `"src/apps_local/ui/ToyboxKeyboard.cpp"`
- `"src/apps_local/ui/ToyboxKeyboard.h"`
- `"src/apps_local/ui/ToyboxMetrics.h"`
- `"src/apps_local/ui/ToyboxScreen.h"`
- `"src/apps_local/ui/ToyboxTokens.h"`
- `"src/apps_local/wavelength/WavelengthActivity.cpp"`
- `"src/apps_local/wordle/WordleActivity.cpp"`
- `"src/apps_local/yahtzee/YahtzeeScreens.cpp"`

## Changes outside the game import

- `".agents/README.md"`
- `".agents/rules/architecture-hal.md"`
- `".agents/rules/coding-standards.md"`
- `".agents/rules/environment.md"`
- `".agents/rules/generated-files-cache.md"`
- `".agents/rules/git-workflow.md"`
- `".agents/rules/hardware-resources.md"`
- `".agents/rules/testing-debugging.md"`
- `".agents/rules/ui-activities.md"`
- `".agents/skills/firmware-handoff/SKILL.md"`
- `".agents/skills/hal-and-abstractions/SKILL.md"`
- `".agents/skills/heap-discipline/SKILL.md"`
- `".agents/skills/refactor-for-review/SKILL.md"`
- `".agents/skills/review-architecture/SKILL.md"`
- `".agents/skills/review-correctness/SKILL.md"`
- `".agents/skills/review-embedded/SKILL.md"`
- `".agents/skills/review-i18n-docs/SKILL.md"`
- `".gitattributes"`
- `".github/scripts/firmware-size-comparison.js"`
- `".github/scripts/firmware-stats.py"`
- `".github/scripts/pr-firmware-comment.js"`
- `".github/workflows/ci.yml"`
- `".github/workflows/crossplay-ci.yml"`
- `".github/workflows/pr-firmware-links.yml"`
- `".github/workflows/release_candidate.yml"`
- `".gitignore"`
- `"LOCAL_SCOPE.md"`
- `"README.md"`
- `"SCOPE.md"`
- `"USER_GUIDE.md"`
- `"docs/README.md"`
- `"docs/apps/README.md"`
- `"docs/apps/instapaper.md"`
- `"docs/apps/notes-design.md"`
- `"docs/apps/readingstats.md"`
- `"docs/apps/rss.md"`
- `"docs/apps/study-anki-compatibility.md"`
- `"docs/apps/study-deck-format.md"`
- `"docs/apps/study-quick-reference.pdf"`
- `"docs/apps/study.md"`
- `"docs/apps/traintracks.md"`
- `"docs/apps/weather.md"`
- `"docs/apps/wikipedia-pack-format.md"`
- `"docs/apps/wikipedia-plan.md"`
- `"docs/building-apps.md"`
- `"docs/buttons.md"`
- `"docs/contributing/architecture.md"`
- `"docs/contributing/touch-and-ui.md"`
- `"docs/controls.md"`
- `"docs/design-language.md"`
- `"docs/dictionary.md"`
- `"docs/eego.md"`
- `"docs/file-formats.md"`
- `"docs/i18n.md"`
- `"docs/install.md"`
- `"docs/picco.md"`
- `"docs/plugin-events.md"`
- `"docs/release-body.md"`
- `"docs/release-notes.md"`
- `"docs/sd-card-fonts.md"`
- `"docs/sd-plugins.md"`
- `"docs/translators.md"`
- `"docs/webserver-endpoints.md"`
- `"docs/webserver.md"`
- `"freeink-sdk"`
- `"host-tests/appsettings/test_appsettings.py"`
- `"host-tests/appslot/run.sh"`
- `"host-tests/appslot/test_appslot.py"`
- `"host-tests/autorelease/run.sh"`
- `"host-tests/boardrls/run.sh"`
- `"host-tests/brand/run.sh"`
- `"host-tests/checksh/run.sh"`
- `"host-tests/clockfloor/run.sh"`
- `"host-tests/clockfloor/test_clockfloor.cpp"`
- `"host-tests/devinput/stubs/InputManager.h"`
- `"host-tests/docsclaims/run.sh"`
- `"host-tests/eego/run.sh"`
- `"host-tests/eego/test_config.py"`
- `"host-tests/fittedtitle/corpus.py"`
- `"host-tests/fittedtitle/run.sh"`
- `"host-tests/fittedtitle/test_fittedtitle.cpp"`
- `"host-tests/headerrow/run.sh"`
- `"host-tests/headerrow/test_header_row.py"`
- `"host-tests/httpdoor/door.py"`
- `"host-tests/httpdoor/run.sh"`
- `"host-tests/instapaper/test_index.cpp"`
- `"host-tests/live/run.sh"`
- `"host-tests/notes/run.sh"`
- `"host-tests/paintfirst/run.sh"`
- `"host-tests/picco/run.sh"`
- `"host-tests/picco/stubs/esp_ota_ops.h"`
- `"host-tests/picco/test_config.py"`
- `"host-tests/picco/test_profile.cpp"`
- `"host-tests/picco/test_updateslot.cpp"`
- `"host-tests/pomodoro/run.sh"`
- `"host-tests/pomodoro/test_pomodoro.cpp"`
- `"host-tests/prewarmscope/test_prewarmscope.cpp"`
- `"host-tests/readingstats/run.sh"`
- `"host-tests/readingstats/test_readingstats.cpp"`
- `"host-tests/readingstats/test_titlefit.cpp"`
- `"host-tests/release/run.sh"`
- `"host-tests/rss/run.sh"`
- `"host-tests/rss/test_rss.cpp"`
- `"host-tests/sdkui/run.sh"`
- `"host-tests/settingsorder/test_settingsorder.py"`
- `"host-tests/ship/run.sh"`
- `"host-tests/sign/run.sh"`
- `"host-tests/sign/test_sign.cpp"`
- `"host-tests/site/install_fn.js"`
- `"host-tests/site/report_fn.js"`
- `"host-tests/site/run.sh"`
- `"host-tests/site/said_fn.js"`
- `"host-tests/sketch/run.sh"`
- `"host-tests/sketch/test_sketch.cpp"`
- `"host-tests/study/make_fixture.py"`
- `"host-tests/study/run.sh"`
- `"host-tests/study/test_page_keys.py"`
- `"host-tests/study/test_paging.cpp"`
- `"host-tests/study/test_stats.cpp"`
- `"host-tests/tilefit/test_tilefit.cpp"`
- `"host-tests/traintracks/run.sh"`
- `"host-tests/traintracks/test_game.cpp"`
- `"host-tests/traintracks/test_generator.cpp"`
- `"host-tests/traintracks/test_traintracks.cpp"`
- `"host-tests/typefold/test_typefold.cpp"`
- `"host-tests/ui/run.sh"`
- `"host-tests/ui/test_ui.cpp"`
- `"host-tests/usbflash/run.sh"`
- `"host-tests/wakepolicy/run.sh"`
- `"host-tests/wallcaption/test_wallcaption.cpp"`
- `"host-tests/wasmstubs/run.sh"`
- `"host-tests/wasmstubs/test_sha.cpp"`
- `"host-tests/weather/abandon.py"`
- `"host-tests/weather/run.sh"`
- `"host-tests/weather/test_weather.cpp"`
- `"host-tests/weather/words.py"`
- `"host-tests/wikipedia/run.sh"`
- `"host-tests/wikipedia/test_core.cpp"`
- `"host-tests/wikipedia/test_failed_pack_repairs.py"`
- `"host-tests/wikipedia/test_install_face.py"`
- `"host-tests/wikipedia/test_keyboard_props.py"`
- `"lib/AsciiText/AsciiText.h"`
- `"lib/BlePageTurner/include/BleKeyBinding.h"`
- `"lib/BlePageTurner/include/BlePageTurner.h"`
- `"lib/BlePageTurner/include/BlePageTurnerJson.h"`
- `"lib/BlePageTurner/library.json"`
- `"lib/BlePageTurner/src/NoRadio.cpp"`
- `"lib/BlePageTurner/src/RadioPolicy.h"`
- `"lib/BlePageTurner/src/RadioPort.h"`
- `"lib/BlePageTurner/src/Runtime.cpp"`
- 720 additional paths are listed in the JSON report.

## Before merging

- Review local Play adapters, reader integration, save formats, and dependency changes.
- Run Play - Build firmware on the actual PR branch; review the package and test output.
- Check the X4 Pro's reader/game/reader journey, saves, frontlight, and sleep/wake.
- Keep CrossInk merge ancestry when merging a CrossInk code-update PR.

This automation never merges PRs, publishes firmware releases, or flashes a device.
