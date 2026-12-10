CS2 Mini — обновление ботов, раундов, смерти и звука

Состав:
- index.html — игра, запускается в браузере.
- sounds/ — звуки выстрелов, перезарядки, переключения оружия, попаданий и смерти.

Что изменено:
1. Раздельные точки появления CT и T; игроки и боты появляются на стороне своей команды.
2. Проверка конца раунда берёт актуальные данные игроков из Firebase и считает только живых по HP. Победа записывается в roundWins.
3. Боты не возрождаются после смерти посреди раунда. Их HP и позиции сбрасываются только при начале следующего раунда.
4. После экрана результата идёт 7-секундная фаза закупки перед началом нового раунда.
5. Сложность берётся из настроек лобби. Добавлен уровень «Эксперт».
6. На «Сложной» около 50% успешных попаданий бота становятся хедшотами. У эксперта реакция и стрельба значительно быстрее.
7. Боты двигаются по трём профилям навигации, у каждого профиля есть три набора маршрутов. Лёгкие и средние боты больше не должны просто стоять и смотреть на противника.
8. После смерти игрока на мини-карте на 3 секунды появляется X; мёртвые игроки больше не отображаются как живые метки.
9. Смерть: 2 секунды до затемнения при хедшоте и 5 секунд при попадании в тело; камера отъезжает от погибшего и приближается к убийце.
10. Добавлена физическая ragdoll-система на Verlet-симуляции: отдельные сегменты тела, суставные ограничения, гравитация, импульс от попадания и реакция на пол/препятствия.
11. Хост может наблюдать после смерти — AI и проверка раунда продолжают работать независимо от локального состояния камеры/паузы.
12. Добавлены звуки выстрелов, перезарядки, доставания оружия, попаданий и смерти.
13. В верхней панели оставлены счёт и аватарки команд; надпись «до 13» убрана.

Важно:
- Физика ragdoll реализована отдельной облегчённой Verlet-симуляцией с суставами и столкновениями; это не импортированный CS:GO ragdoll asset и не сторонний rigid-body движок.
- В переданном архиве в папке USP не оказалось отдельного звука выстрела USP: там присутствует файл ump45-1.mp3, он используется как звук выстрела для слота USP.
- Проверена синтаксическая корректность JavaScript и наличие всех файлов звука, на которые ссылается HTML. Полноценный сетевой матч с Firebase из этой среды запустить нельзя — проверь игру в своём лобби.

Запуск:
1. Распакуй ZIP целиком, не отделяя папку sounds от index.html.
2. Открой index.html через свой обычный способ запуска проекта/хостинг.
3. Для сетевой игры нужен доступ к Firebase, как и в предыдущей версии.


Update 2026-11-30:
- Added a lobby option for friendly fire against AI teammates. When enabled, AI teammates retaliate against the player who damages them; retaliation ends when the target is eliminated or the timer expires.
- Added a synchronized 7-second inter-round buy/freeze phase. Players and AI are locked; AI are placed at team spawns; the next round starts after the timer.


Update 2026-12-01:
- Replaced blocky player silhouettes with rounded tactical character shapes and smoother gait/body motion.
- Added a first-person procedural weapon model for rifle, SMG, pistol and knife slots, with draw and reload motion.
- Added weapon-HUD swipe gestures on touch: up selects a pistol, left selects knife, right cycles primary weapons; down only selects C4 if the player has a C4 item. This build has no C4 inventory/weapon implementation, so down currently does nothing rather than equipping a nonexistent bomb.
- Reworked death bodies into an articulated Verlet ragdoll simulation with gravity, joint constraints, headshot impulse, floor response and approximate wall collision.
- Made player/bot HP, killer identity, weapon, hit zone and combat statistics update atomically in Firebase so the death camera reads the actual last attacker instead of racing separate writes.
- Death camera now pulls back, approaches the killer and then locks its final angle before the fade.
- Enemy weapon shots are replicated as positional audio: volume falls with distance, walls muffle the sound, and stereo pan indicates direction.
- Added the supplied round-buy sound and connected the supplied helmet, kevlar, damage and two headshot sounds. The 3D game view is desaturated during the buy phase and returns to color when the round starts.
- The existing 7-second buy freeze remains: players, AI and replacement bots cannot move or fire until the phase ends. Movement inputs are cleared on round result/buy transitions, while camera look remains available.

Checks: JavaScript syntax and referenced local audio paths were checked. A live Firebase match and mobile-device physics/performance still need in-game testing. The character/weapon meshes are procedural placeholders, not imported CS:GO asset models.
