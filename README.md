# Anbennar 1444 Atlas
Look up countries, missions, trade and races on an in-game style map of Anbennar at its 1444 start, faster than launching the game.
It reads the mod files already on your PC, including submods and translations.

**[Download](#5-download)** · ⚠ Contains spoilers for missions and events

안베나르의 1444년 시작 시점을 인게임 같은 지도에서 찾아봅니다. 국가, 미션, 무역, 종족을 게임을 켜는 것보다 빠르게 볼 수 있습니다.
내 컴퓨터에 있는 모드 파일을 읽으므로 서브 모드와 번역도 반영됩니다.

**[다운로드](#5-다운로드)** · ⚠ 미션과 이벤트의 스포일러가 있습니다

**From the start window to a mission's requirements in seconds.**

**시작 창에서 미션 조건까지 몇 초면 됩니다.**

<p><img src="images/01_start_to_mission.gif" width="100%" alt="From the start window to a mission's requirements in seconds."></p>

## 1. Why I made this
Anbennar is a huge mod, packed with content. All that content makes the game more fun to play, but it also means an even longer wait to start it. In my experience, reading something next to the in-game screen, or checking submod compatibility and new information (mission content and modifiers above all) meant launching and closing EU4 and its mods again and again. With every long wait, I had less energy and less excitement left for the game itself. Not a pleasant experience.

Some information is easy to find through the many tools on GitHub, the community and the dev diaries. But Anbennar is so rich that other things are much harder to look up quickly: regions, trade nodes, minority races, religions (and their holy sites), where the holds are. They take a moment to check in the game, but unless you know them by heart, you have to launch it first. I also wanted community translations to work, for players who do not play in English, and I wanted to see everything that submods change or add, quickly and in one place, without starting Anbennar.

So I made a map that reads Anbennar-compatible submods as they are. Once a setup has been prepared, it opens in seconds.

안베나르는 풍부하고 많은 콘텐츠가 포함된 대형 모드입니다. 많은 콘텐츠는 게임 플레이를 더욱 즐겁게 만들지만, 켜는 데 더욱 오래 걸린다는 것 역시 의미합니다. 이 때문에 저의 경험상, 인게임 정보를 화면과 함께 읽거나, 서브 모드의 호환성과 새 정보(특히 미션 콘텐츠와 모디파이어 등)를 확인하려면 EU4와 모드를 켜고 끄는 것을 반복해야 했고, 긴 기다림이 반복될 때마다 게임 본편을 플레이할 체력과 기대감도 점차 줄어들었습니다. 유쾌한 경험은 아니죠. 

GitHub의 여러 tool과 커뮤니티, 개발일지 등을 참고하면 몇몇 정보는 쉽게 얻을 수 있습니다. 하지만 Anbennar의 콘텐츠는 매우 풍부하기에, 권역·무역 노드·소수 종족·종교(+성지)·홀드 위치처럼 인게임 내에서 간단히 볼 수 있지만, 외우지 않으면 켜기 전까지 모르는 정보들을 빠르게 찾는 건 상대적으로 어려운 일입니다. 또한 비영어권 유저들을 위한 커뮤니티 번역본도 호환되기를 바랐고, Anbennar의 서브 모드들이 변경하거나 추가한 사항도 Anbennar 본편을 켜지 않고 빠르게, 한꺼번에 보고 싶었습니다.

그래서 한 번 만들어두면 다음부터는 지도가 몇 초 만에 열리고, Anbennar와 호환되는 서브 모드를 그대로 읽는 지도를 만들었습니다.

## 2. Compatibility
The Atlas reads mod files directly, so the map is built from the submods and translations you use.

| | Submods that… | Examples |
|---|---|---|
| ✅ Works | change the **information** on the map: countries, missions, 1444 province data, trade goods, great projects, ideas, text | Monuments, Goods & Buildings, translations |
| ⚠ Opens, but take care | let any country **pick another country's missions** | Anbennar - MissionSelector |
| ❌ Does not work | replace the **province map itself** (`map/provinces.bmp` or `map/definition.csv`) | Planes of Anbennar - Map Expansion, Britian in Anbennar |

Unsupported submods are marked in the start window and cannot be turned on.

> ⚠ **With Anbennar - MissionSelector on, do not rely on the numbers for each country.** The map opens without errors, but missions that any country can pick are attached to every country as missions “added later”. This makes the modifier and claim counts, **Compare countries** and the **Reward effects** filter much higher than they should be (Lorent: 14 → 80 modifiers, 164 → 488 claims). Some countries also lose their mission path buttons, and the rest of the data takes longer to load after the map opens.

모드 파일을 그대로 읽으므로 쓰고 있는 서브 모드와 번역에 따라 지도가 구성됩니다.

| | 서브 모드가 바꾸는 것 | 보기 |
|---|---|---|
| ✅ 됨 | 지도의 **정보**: 국가, 미션, 1444년 프로빈스 정보, 무역 상품, 대규모 계획, 이념, 글 | 기념물 모드, Goods & Buildings, 번역 모드 |
| ⚠ 열리지만 주의 | 어느 국가든 **다른 국가의 미션을 고를 수 있게** 하는 것 | Anbennar - MissionSelector |
| ❌ 안 됨 | **프로빈스 지도 파일** 자체(`map/provinces.bmp`, `map/definition.csv`) | Planes of Anbennar - Map Expansion, Britian in Anbennar |

지원 불가능한 서브 모드는 시작 창에 표시되고 켤 수 없습니다.

> ⚠ **Anbennar - MissionSelector를 켰을 때는 국가별 수치를 그대로 믿지 마십시오.** 지도는 오류 없이 열립니다. 다만 어느 국가든 고를 수 있는 미션이 모든 국가에 ‘나중에 추가’되는 미션으로 붙습니다. 그래서 모디파이어와 클레임의 수, ‘국가별 수치 비교’, ‘보상 효과’ 필터의 결과가 실제보다 훨씬 크게 나옵니다(Lorent: 모디파이어 14 → 80개, 클레임 164 → 488개). 일부 국가에서는 미션 경로 버튼이 나오지 않고, 지도가 열린 뒤 나머지 데이터를 불러오는 시간도 더 깁니다.

The GitLab version works too.

GitLab판도 호환됩니다.

<p><img src="images/02_gitlab_redglades.png" width="100%" alt="The GitLab version works too."></p>

Community translations also work (Steam Workshop versions tested).

워크샵 번역 모드 역시 호환됩니다.

<p><img src="images/03_translations.png" width="100%" alt="Community translations also work (Steam Workshop versions tested)."></p>

Four monument submods: 212 → 394 great projects.

기념물 모드 넷: 대규모 계획 212 → 394개.

<p><img src="images/04-1_base.png" width="49%" alt="Four monument submods: 212 → 394 great projects."> <img src="images/04-2_monuments.png" width="49%" alt="Four monument submods: 212 → 394 great projects."></p>

1.37 Doge's Anbennar - Goods & Buildings: new content, such as added trade goods, works too.

1.37 Doge's Anbennar - Goods & Buildings: 무역 상품 추가 등, 새 콘텐츠를 넣어도 동작합니다.

<p><img src="images/05-1_base.png" width="49%" alt="1.37 Doge's Anbennar - Goods & Buildings: new content, such as added trade goods, works too."> <img src="images/05-2_goods.png" width="49%" alt="1.37 Doge's Anbennar - Goods & Buildings: new content, such as added trade goods, works too."></p>

<details><summary>Tested mods and versions / 시험한 모드와 버전</summary>

| Type | Mod | Version |
|---|---|---|
| Main | Anbennar: A Fantasy Total Conversion | 1.37.5, updated 2026-05-17 |
| Main | Anbennar-PublicFork (GitLab) | files from 2026-12-23 |
| Submod | Anbennar - Cannorian Monuments | 2026-11-30 |
| Submod | Anbennar - Dwarven Monuments | 2026-11-30 |
| Submod | Anbennar - Haless & Aelantir Monuments | 2026-11-30 |
| Submod | Sarhal Monuments | 2026-07-02 |
| Submod | 1.37 Doge's Anbennar - Goods & Buildings | 2026-12-26 |
| Submod | 1.37 Doge's Anbennar - Ideas & Policies | 2026-12-26 |
| Submod | 1.37 Doge's Anbennar - Estate System | 2026-05-09 |
| Submod | Dwarven Knowledge | 1.6, 2026-12-17 |
| Submod | Monsters Gone Wild | 2025-01-19 |
| Submod | Shattered Anbennar | 2026-07-20 |
| Submod | Anbennar Submod: Aelnar | 2026-08-07 |
| Submod | Anbennar Flag Overhaul | 2026-08-08 |
| Submod | Anbennar - More Mythical Cavalry | 2025-09-02 |
| Submod | Anbennar - MissionSelector | 2026-05-20 (opens, but see the warning above) |
| Korean | Anbennar Korean 한글화 | 2026-08-17 |
| Korean | Anbennar Dwarven Knowledge KR Translation | 2026-06-23 (some newer names show as codes) |
| German | Anbennar German Translation | 1.0.0, 2026-07-19 |
| French | Anbennar_VF | 2026-08-04 |
| French | Anbennar Traduction Fr | 2026-12-28 |
| Russian | Anbennar: Russian localisation LITE [Beta] | 0.31, 2026-12-26 (partial, so some text stays English) |
| Russian | Anbennar - Cannorian Monuments [Russian localisation] | 2026-05-15 |
| Japanese | -JP Anbennar | 2025-04-09 (newer text stays English) |
| Chinese | Sarhal Monuments CN Loc | 2026-06-20 (only the text of Sarhal Monuments) |

A Chinese translation of Anbennar itself has not been tested. Translations made for the base game only, such as EU4 Russian localisation LITE by GEKS, are not listed in the start window.
</details>

## 3. Features

**Twelve map modes, one map.** Political, trade, trade goods, culture, race, religion, terrain, development, great projects, regions, subcontinents and a blank map. Some province modifiers can be shown on the map as well.

**열두 가지의 맵 모드를 지원합니다.** 정치, 무역, 무역 상품, 문화, 종족, 종교, 지형, 개발도, 대규모 계획, 권역, 아대륙, 빈 지도. 몇몇 지역 모디파이어도 화면 내 출력할 수 있습니다.

<p><img src="images/06_map_modes.gif" width="100%" alt="Twelve map modes, one map."></p>

**Not sure who to play?** Check the main data from the 1444 start, such as region, culture, religion and government, along with the focus and rewards of each country's missions (you can turn these off if you would rather not see them). You can also show only the countries with unique missions. The mission window shows each country's missions, the modifiers those missions give (permanent ones included), linked events and more.

**어느 국가로 할지 고민된다면.** 권역, 문화, 종교, 정부 등 시작 시점의 주요 데이터와, 각 국가들의 미션 성격과 보상도 확인할 수 있습니다 (보고 싶지 않다면 따로 켜고 끌 수 있습니다.) 고유 미션이 있는 국가들만 따로 골라 볼 수 있습니다. 미션 창에서 국가의 미션과 그 미션이 주는 모디파이어(영구 포함), 연계 이벤트 등을 추가로 확인할 수 있습니다.

<p><img src="images/07-1_pick_country.gif" width="100%" alt="Not sure who to play?"></p>

<p><img src="images/07-2_mission.gif" width="100%" alt="Not sure who to play?"></p>

<p><img src="images/07-3_icons.png" width="100%" alt="Not sure who to play?"></p>

**Compare every country at once.** Put all 925 starting countries side by side as a table, bar chart or scatter plot: development, unique missions, claims and modifiers from missions. Then compare the figure you pick on a choropleth map.

**모든 국가를 한꺼번에 비교합니다.** 시작 시점 국가 925개의 개발도, 고유 미션, 클레임, 미션으로 얻는 모디파이어를 표, 막대, 분포도로 견주고, 고른 수치를 단계구분도로 비교 가능합니다.

<p><img src="images/08_compare_table.png" width="49%" alt="Compare every country at once."> <img src="images/08_compare_map.png" width="49%" alt="Compare every country at once."></p>

**See where trade flows.** Click a node to see its incoming and outgoing nodes, then click a node in the chart to follow the direction of trade.

**무역이 어디로 흐르는지 봅니다.** 노드를 누르면 유입 노드와 유출 노드가 나오고, 그림 속 노드를 눌러 무역 방향을 쉽게 파악할 수 있습니다.

<p><img src="images/09_trade_nodes.gif" width="100%" alt="See where trade flows."></p>

**See the claims your missions give on the map.** Click a mission to keep only the provinces it gives claims on.

**미션이 주는 클레임을 지도에서 봅니다.** 미션 하나를 누르면 그 미션이 클레임을 주는 프로빈스만 남습니다.

<p><img src="images/10_claims.gif" width="100%" alt="See the claims your missions give on the map."></p>

**Left-click for the main info of the current map, right-click for province info. You can swap them in Settings.** Province info shows details of the province and the missions related to it. Some map modes show other info first, and you can switch with a button.

**왼쪽 클릭은 그 지도의 주요 정보, 오른쪽 클릭은 프로빈스 정보. 설정에서 변경 가능.** 프로빈스 정보에서는 그 프로빈스의 정보와, 관련된 미션을 볼 수 있습니다. 몇몇 지도 모드에서는 다른 정보를 우선 출력하며, 버튼을 눌러 변경 가능합니다. 

<p><img src="images/11_clicks.gif" width="100%" alt="Left-click for the main info of the current map, right-click for province info. You can swap them in Settings."></p>

**Races, including minorities.** Solid colour is the majority race, hatching marks a minority.

**소수 종족까지 보이는 종족 지도.** 단색은 다수 종족, 빗금은 소수 종족입니다.

<p><img src="images/12_races.png" width="100%" alt="Races, including minorities. Solid colour is the majority race, hatching marks a minority."></p>

\* 소수종족도 볼 수 있습니다.

**Dwarven holds, centers of trade and holy sites at a glance.** Turn on only the markers you need.

**홀드, 무역 중심지, 성지를 한눈에.** 필요한 표시만 켜서 봅니다.

<p><img src="images/13_serpentspine.png" width="100%" alt="Dwarven holds, centers of trade and holy sites at a glance. Turn on only the markers you need."></p>

Pin a country window to see two mission trees side by side. Ultrawide monitors work too.

국가 창을 고정해 미션 둘을 나란히 봅니다. 와이드 모니터에서도 동작합니다.

<p><img src="images/14_two_windows.png" width="100%" alt="Pin a country window to see two mission trees side by side. Ultrawide monitors work too."></p>

What it takes to form, trigger or release a country.

형성, 이벤트, 해방 국가가 되는 조건을 봅니다.

<p><img src="images/15_form.png" width="100%" alt="What it takes to form, trigger or release a country."></p>

All temporary and permanent modifiers a country's missions give.

국가의 미션이 주는 임시·영구 모디파이어를 모아 봅니다.

<p><img src="images/16_rewards.png" width="100%" alt="All temporary and permanent modifiers a country's missions give."></p>

Price change events for trade goods, and what each religion does.

상품의 가격 변동 이벤트와 종교의 효과를 봅니다.

<p><img src="images/17-1_wine_price.png" width="49%" alt="Price change events for trade goods, and what each religion does."> <img src="images/17-2_regent_court.png" width="49%" alt="Price change events for trade goods, and what each religion does."></p>

Odds for trade goods that are still unknown.

아직 정해지지 않은 상품의 확률을 봅니다.

<p><img src="images/18_unknown_goods.png" width="100%" alt="Odds for trade goods that are still unknown."></p>

Other permanent province modifiers in a sortable table (10 or more provinces).

기타 지역 모디파이어를 정렬표로 봅니다(프로빈스 10 이상).

<p><img src="images/19_modifier_table.png" width="100%" alt="Other permanent province modifiers in a sortable table (10 or more provinces)."></p>

Search countries, missions, cultures, buttons and settings in one box.

국가, 미션, 문화, 버튼, 설정을 한 칸에서 검색합니다.

<p><img src="images/20_search.gif" width="100%" alt="Search countries, missions, cultures, buttons and settings in one box."></p>

Paint your own map and save it as PNG, JPG, WebP, PSD or Aseprite.

지도를 직접 칠해 PNG, JPG, WebP, PSD, Aseprite로 저장합니다.

<p><img src="images/21_paint.gif" width="100%" alt="Paint your own map and save it as PNG, JPG, WebP, PSD or Aseprite."></p>

Dark and light themes.

어두운 테마와 밝은 테마.

<p><img src="images/22-1_dark.png" width="49%" alt="Dark and light themes."> <img src="images/22-2_light.png" width="49%" alt="Dark and light themes."></p>

**Also included:** six display languages (Korean, English, German, French, Russian and Japanese), map mode order, fonts, cursors and a short guide for each map.

**그 밖에:** 화면 언어 여섯(한국어, 영어, 독일어, 프랑스어, 러시아어, 일본어), 맵 모드 차례, 글꼴, 커서, 지도별 안내를 지원합니다.

## 4. How it works and things to know

### How loading works
The Atlas reads your mod files, builds a map from them and saves it, so it opens right away from then on. The map for Anbennar itself comes with the program. It only reads your mod and game files and never changes them.

> **A new setup (Anbennar + submods) needs preparing only once, the first time you open it.** With submods such as monuments or trade goods, the map opens in 2–7 seconds. With a translation, another main mod or submods that change province data, it takes up to 4 minutes. The rest, such as mission requirements and rewards, loads while you use the map, usually within 5 minutes.

**What is a new setup (“combination” in the program)?**<br>
Any difference in the main mod or submods makes a new setup. Submods can change the same things, so each new setup is calculated and saved separately to avoid errors. (Anbennar / Anbennar + submod A / Anbennar + submod B / Anbennar + submod A + B are all different setups.)

**Why does it take so long to open a new setup?**<br>
The Atlas reads all the countries, missions, events, trade data and more from the mod files, then links mission requirements, rewards and claims together. This lets it find more accurately which main mod data a submod changes, and save it. The result is saved in a cache, so after that only what changed is updated.

**Every new setup adds about 2–35 MB. Can I delete it?**<br>
Yes. In the start window, choose **Clear cache**, then **Delete everything**. Your settings, paintings, added mods and the map for Anbennar itself are kept, and a deleted setup is built again the next time you open it.

> ⚠ **Keep at least 4 GB of memory free when you open a new setup.** If you are short on memory, close the game, your web browser or other programs first. Below 4 GB the start window shows how much is left, and below 1.5 GB loading may take very long.

<details><summary>Specs: speed, disk space, memory</summary>

### Speed

| Setup | Map opens in |
|---|---|
| Anbennar on its own | 2–3 s* |
| **Reopening** a **saved setup** | 2–3 s |
| Opening another main mod (such as the GitLab version) or a translation mod (translation only) for the **first time** | 90–240 s |
| Adding submods that change province data (development, new countries) and opening them for the **first time** | 60–120 s |
| Adding other submods (monuments, trade goods and so on) and opening them for the **first time** | 2–7 s |

\* While the bundled data matches your Anbennar version (at release: the version updated on 17 May 2026, 10:41 UTC). After an Anbennar update, it is prepared again once.

### Disk space
| | Size |
|---|---|
| ZIP | about 165 MB |
| **Unzipped, with the data for Anbennar** | **about 275 MB** |
| First setup with another main mod or translation | + about 35 MB per saved setup |
| Setup where only the submods differ | + 2–10 MB per saved setup |
| Shared cache | about 55 MB with one translation, about 285 MB with five |

The last eight setups are kept. You can remove them with **Clear cache** in the start window.

### Memory
| | RAM |
|---|---|
| In use | 300–500 MB (up to 1.3 GB with integrated graphics) |
| Idle | 150–260 MB (about 440 MB with integrated graphics) |
| Preparing a new setup (before the map opens) | 3–4 GB |
| Until the rest is loaded after the map opens | 2–3.5 GB |

<p><img src="images/23_new_setup.png" width="100%" alt="Preparing a new setup in the start window"></p>

</details>

### ⚠ Spoilers
The Atlas shows every mission, reward, claim and formable country, including late-game story text. If you want to discover a country's story by playing it, do not open its missions.

### Not included
| Not shown | What you can see instead |
|---|---|
| Disasters | |
| Unique government mechanics | Government reforms and estate privileges that missions unlock |
| Magic and artificery | Countries whose ruler or heir is a mage |
| Some religious mechanics (schools, and number-based systems such as harmony) | Church aspects, blessings, deities, cults, fervor, religious reforms, isolationism |
| Decisions | Decisions that form a country, with their requirements |
| Other shared events | Start events, events from missions, trade good price events, events that create a country |

The items above depend on values that shift with how you play, and some of them change sharply in content and format with each update.

The map shows 11 November 1444. The Atlas reads start events but does not run them, so map data that events and the like fill in or change after the game starts is not reflected (for example, each country's racial tolerance).

**지도 불러오기 방식**

Atlas는 모드 파일을 읽어 지도를 만들고, 만든 지도를 저장해 두었다가 다음부터는 바로 엽니다. Anbennar 본편의 지도는 프로그램에 함께 들어 있습니다. 모드와 게임 파일은 읽기만 하고 고치지 않습니다.

> **새 조합(본편 + 서브 모드)은 처음 한 번만 준비합니다.** 기념물이나 무역 상품 같은 서브 모드는 지도가 2~7초에 열리고, 번역이나 다른 메인 모드, 프로빈스 정보를 바꾸는 서브 모드는 최대 4분이 걸립니다. 미션의 조건과 보상 등 나머지는 지도를 보는 동안 채워지며, 보통 5분 안에 끝납니다.

**새 조합이 무엇인가요?**<br>
메인 모드와 서브 모드의 구성이 하나라도 다르면 새 조합입니다. 서브 모드끼리 같은 내용을 바꾸는 경우도 있으므로, 오류가 나지 않도록 새 조합마다 계산해 따로 저장합니다. (본편 / 본편 + 서브 모드 A  / 본편 + 서브 모드 B / 본편 + 서브 모드 A + B  모두 다른 경우입니다.) 

**새 조합을 보는데 왜 이렇게 오래 걸리나요?**<br>
모드 파일에서 국가, 미션, 이벤트, 무역 정보 등을 모두 읽고, 미션의 조건과 보상, 클레임을 서로 연결하기 때문입니다. 이 방법을 이용해 서브 모드가 변경하는 메인 모드의 데이터를 더 정확하게 찾아 저장합니다. cache를 저장해 이후부터는 변경된 내역만 업데이트합니다.

**새 조합을 만들 때마다 약 2~35MB가 쌓이는데 지워도 되나요?**<br>
네, 지워도 됩니다. 시작 창의 ‘캐시 삭제’에서 ‘모두 삭제’를 누르면 됩니다. 설정과 채색, 추가한 모드, 본편의 지도는 남고, 지운 조합은 다음에 열 때 다시 만듭니다.

> ⚠ **새 조합으로 지도를 열 때는 메모리를 4GB 이상 비워 두십시오.** 메모리가 부족하다면 게임이나 웹 브라우저 등을 먼저 닫는 것이 좋습니다. 4GB보다 적으면 시작 창에 남은 양이 나오고, 1.5GB보다 적으면 매우 오래 걸릴 수 있습니다.

<details><summary>스펙: 속도, 용량, 메모리</summary>

**속도**

| 조합 | 지도가 열리기까지 |
|---|---|
| Anbennar 본편만 | 2~3초* |
| 이전에 **저장된 조합**으로 **다시 열** 경우 | 2~3초 |
| 다른 메인 모드(GitLab 버전 등)나 번역 모드(번역만 담긴 것)를 **처음** 열 때 | 90~240초 |
| 프로빈스 정보(개발도, 국가 추가) 를 바꾸는 서브 모드 등을 추가하고, **처음** 열 때 | 60~120초 |
| 그 밖의 서브 모드(기념물, 무역 상품 등)를 추가하고 **처음** 열 때 | 2~7초 |

\* 함께 담긴 자료와 Anbennar의 판이 같을 때입니다. (릴리즈 시점 기준 2026년 5월 17일 오후 7시 41분 업데이트 버전) Anbennar가 업데이트되면 처음 한 번은 다시 준비합니다.

**용량**

| | 크기 |
|---|---|
| ZIP | 165MB쯤 |
| **압축을 푼 뒤(본편 자료 포함)**| **275MB쯤** | 
| 메인 모드나 번역을 바꾼 첫 조합 |  저장 조합 하나 당 + 35MB쯤 |
| 서브 모드만 다른 조합 |  저장 조합 하나 당 + 2 ~ 10MB |
| 공용 캐시 | 번역 모드 하나면 55MB쯤, 다섯이면 285MB쯤 |

최근 여덟 조합까지 남습니다. 시작 창의 ‘캐시 삭제’로 지울 수 있습니다.

**메모리 사용**

| | RAM |
|---|---|
| 사용 중 | 300~500MB (내장 그래픽이면 1.3GB까지) |
| 비활성화 상태 | 150~260MB (내장 그래픽이면 440MB쯤) |
| 새 조합을 준비할 때 (지도가 열리기 전) | 3GB ~ 4GB|
| 열린 뒤 나머지 데이터를 불러오기까지 | 2~3.5GB |

<p><img src="images/23_new_setup.png" width="100%" alt="Preparing a new setup in the start window"></p>

</details>

**⚠ 스포일러 주의**

모든 미션과 보상, 클레임, 형성 국가가 나오며 후반의 이야기 글도 들어 있습니다. 직접 플레이하며 알아 가고 싶은 국가는 미션 창을 열지 마십시오.

**출력하지 않는 정보**

| 나오지 않음 | 대신 볼 수 있는 것 |
|---|---|
| 재앙 | |
| 고유 정부 콘텐츠 | 미션으로 해금되는 정부 개혁과 계층 특권 |
| 마법과 마공학 | 통치자나 후계자가 마법사인 국가 |
| 일부 종교 기능(학파, 조화처럼 수치로 된 것) | 교회 특성, 축복, 주신, 숭배, 열정, 종교 개혁, 고립주의 |
| 디시전 | 국가를 형성하는 디시전과 그 조건 |
| 기타 공용 이벤트 | 시작 이벤트, 미션으로 일어나는 이벤트, 상품 가격 변동 이벤트, 국가가 생기는 이벤트 |

위 항목들은 이후 플레이 방향에 따라 유동적으로 변동하는 값이며, 또한 일부 기능의 경우 업데이트마다 내용과 형식이 급격히 변화하는 값입니다.  
지도의 기준은 1444년 11월 11일입니다. 시작 이벤트들을 읽기만 하고 실제로 일으키지는 않으므로, 게임이 시작된 뒤 이벤트 등으로 인해 지도 데이터를 채우거나 바꾸는 것은 반영하지 않습니다. (예 : 국가 별 종족 관용도)

## 5. Download
**[Latest release](https://github.com/mental54/Anbennar-1444-Atlas/releases/latest)**

**You need**
- Windows with WebView2 (already part of Windows 11; on Windows 10, version 1903 or later, most PCs already have it, and you can get it free from [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/) if yours does not). Windows N editions also need the Media Feature Pack.
- Anbennar, from the Steam Workshop (found automatically) or copied into `Put mod folders here`
- Europa Universalis IV is optional. Without it, icons and text from the base game are missing.

**Install and first launch**
1. Unzip the whole folder, then run `Anbennar 1444 Atlas.exe`.

   <p><img src="images/24_unzipped_folder.png" width="692" alt="The unzipped folder"></p>

2. Windows may warn you because the program is not signed. Choose **More info**, then **Run anyway**. If Smart App Control is on in Windows 11, the program may not run.

   <p><img src="images/25_windows_warning_ko.png" width="529" alt="The Windows warning, on a Korean system"></p>

3. On first launch, the program automatically looks for your Steam and Workshop mods. If a mod is not on the Workshop, copy its whole folder into `Put mod folders here`, in the same folder as `Anbennar 1444 Atlas.exe`. (You can also paste in the original Anbennar and the GitLab version by hand if you want them.)
4. Pick the main mod, tick the submods you want, and press **Open map** (**Build data and open** for a setup you open for the first time).

   <p><img src="images/26_start_window.png" width="100%" alt="The start window: 1 main mod, 2 submods, 3 Open map"></p>

The start window tells you when a new version is out (you can turn this off). To uninstall, delete the folder. Your paintings and settings are in `Save`.

<a id="5-다운로드"></a>**[최신 버전](https://github.com/mental54/Anbennar-1444-Atlas/releases/latest)**

**필요한 것**
- WebView2가 있는 Windows(Windows 11에는 들어 있음. Windows 10은 1903 버전 이상이며 대부분 이미 들어 있고, 없으면 [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/)에서 무료로 받을 수 있음). Windows N 에디션은 미디어 기능 팩도 필요합니다.
- Anbennar. 창작마당에서 구독한 것은 저절로 찾고, 따로 받은 것은 `Put mod folders here`에 넣습니다.
- Europa Universalis IV는 없어도 됩니다. 없으면 게임 본편의 아이콘과 글이 빠집니다.

**설치와 첫 실행**
1. 압축을 모두 푼 뒤 `Anbennar 1444 Atlas.exe`를 실행합니다.

   <p><img src="images/24_unzipped_folder.png" width="692" alt="The unzipped folder"></p>

2. 서명이 없는 프로그램이라 Windows가 경고할 수 있습니다. ‘추가 정보’ → ‘실행’을 누릅니다. Windows 11의 스마트 앱 컨트롤이 켜져 있으면 실행되지 않을 수 있습니다.

   <p><img src="images/25_windows_warning_ko.png" width="529" alt="The Windows warning, on a Korean system"></p>

3. 처음 실행하면 프로그램이 자동으로 사용자의 Steam과 workshop의 모드들을 검색합니다. workshop에 없는 모드는 `Anbennar 1444 Atlas.exe`와 같은 폴더에 있는 `Put mod folders here`에 모드 폴더째 복사해 넣어 주십시오. (Anbennar 원본과 GitLab 버전도 원할 경우 수동으로 붙여넣을 수 있습니다.)  
4. 메인 모드를 고르고 원하는 서브 모드를 체크한 뒤 ‘지도 열기’(처음 여는 조합은 ‘자료를 만들고 열기’)를 누릅니다.

   <p><img src="images/26_start_window.png" width="100%" alt="The start window: 1 main mod, 2 submods, 3 Open map"></p>

새 버전이 나오면 시작 창이 알려 줍니다(끌 수 있음). 지울 때는 폴더를 지우면 됩니다. 채색과 설정은 `Save`에 있습니다.

## 6. Credits
- **Anbennar** and its lore, missions and art belong to the Anbennar team. Mission designers are named in each country window when the mod names them.
- **Europa Universalis IV** belongs to Paradox Interactive.
- Thanks to the authors of the submods and translations shown above.
- Similar tools worth a look: [Unofficial Anbennar Compendium](https://github.com/DavyJones5343/UnofficialAnbennarCompendium), [Anbennar Mission Viewer](https://github.com/mihkelKuuskull/anbennar-missions), [Anbennar Mission Atlas](https://github.com/markovmagnifico/anbennar-mission-atlas).
- Built with Python, NumPy, OpenCV, Pillow and Microsoft WebView2. Their licences are in the program folder.

### AI usage
Most of the code, the simplified icons and some of the Korean translation were made with Claude (Anthropic) under my direction. I decided the features and tested the program myself. The program does not use AI while it is running.

### Contact and removal
This is an unofficial, non-commercial fan project. It is not affiliated with Paradox Interactive or the Anbennar team.
If you own any material used here and want it changed or removed, please open an issue in this repository or email iwyh994598@gmail.com. I will remove it.
If you find a bug, please report it in the Issues of this repository.

- **Anbennar**의 설정, 미션, 그림은 Anbennar 팀의 것입니다. 모드에 미션 제작자가 적혀 있으면 국가 창에 이름이 나옵니다.
- **Europa Universalis IV**는 Paradox Interactive의 것입니다.
- 위에 나온 서브 모드와 번역 모드의 제작자분들께 감사드립니다.
- 비슷한 도구: [Unofficial Anbennar Compendium](https://github.com/DavyJones5343/UnofficialAnbennarCompendium), [Anbennar Mission Viewer](https://github.com/mihkelKuuskull/anbennar-missions), [Anbennar Mission Atlas](https://github.com/markovmagnifico/anbennar-mission-atlas).
- Python, NumPy, OpenCV, Pillow, Microsoft WebView2로 만들었습니다. 라이선스 문구는 프로그램 폴더에 있습니다.

**AI 사용**

코드 대부분과 단순화한 아이콘, 한국어 번역의 일부는 제 지시에 따라 Claude(Anthropic)로 만들었습니다. 기능은 제가 정하고 직접 시험했습니다. 프로그램이 실행되는 동안에는 AI를 쓰지 않습니다.

**문의와 삭제 요청**

비공식·비영리 팬 프로젝트이며 Paradox Interactive, Anbennar 팀과 관련이 없습니다. 이곳에 쓰인 자료의 권리자께서 수정이나 삭제를 바라시면 이 저장소의 Issues나 iwyh994598@gmail.com으로 알려 주십시오.
오류를 찾으면 이 저장소의 Issues에 알려 주십시오.
