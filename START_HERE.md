# START HERE - 鷹盾與晨星核 II：日出之後

Shared skill zip to download and install: `skill_download/video_production_skill_v4_13.zip`

**Read `skill/SKILL.md` first.** Run every command with this package's copy: `python3 skill/scripts/video_toolkit.py <command>`.

- Status: in_progress (rev 37); finished 6/18 segments
- Next segment: 7 - unclaimed (run claim first)
- Previous segment video: segments/seg06_v2.mp4
- Its real last frame (for comparison, not a generation input): anchors/seg06_anchor.png

## Segment 7 opens here
- Boundary with previous segment: hard_cut
- First shot 19: setup C7, framing S7_1, 特寫, 平視
- Required start state: {"凱恩": {"screen_side": "center", "pose": "西岸橋頭蹲下檢查橋板", "hands": {"left": "shield", "right": "sword"}, "held_props": ["shield", "sword"], "injuries": ["左前臂擦傷", "臉頰血痕"], "wardrobe_damage": ["酒紅披風下擺破損"], "gaze": "前方"}, "莉雅": {"screen_side": "left", "pose": "停在凱恩西側身後等待，右掌朝上引導核心", "hands": {"left": "empty", "right": "palm_up引導晨星核（核心飄浮於掌上10公分）"}, "held_props": ["晨星核（完整發光球體，飄浮於右掌上方10公分）"], "injuries": ["魔力耗竭"], "wardrobe_damage": ["長袍下擺撕裂"], "gaze": "前方"}, "黑騎士": {"screen_side": "left", "pose": "霧中騎馬接近林緣", "hands": {"left": "持韁繩", "right": "empty"}, "held_props": ["黑馬"], "injuries": [], "wardrobe_damage": [], "gaze": "前方"}}
- Planned end state of previous segment (compare with the real last frame): {"凱恩": {"screen_side": "center", "pose": "西岸橋頭蹲下檢查橋板", "hands": {"left": "shield", "right": "sword"}, "held_props": ["shield", "sword"], "injuries": ["左前臂擦傷", "臉頰血痕"], "wardrobe_damage": ["酒紅披風下擺破損"], "gaze": "前方"}, "莉雅": {"screen_side": "left", "pose": "停在凱恩西側身後等待，右掌朝上引導核心", "hands": {"left": "empty", "right": "palm_up引導晨星核（核心飄浮於掌上10公分）"}, "held_props": ["晨星核（完整發光球體，飄浮於右掌上方10公分）"], "injuries": ["魔力耗竭"], "wardrobe_damage": ["長袍下擺撕裂"], "gaze": "前方"}, "黑騎士": {"screen_side": "left", "pose": "霧中騎馬接近林緣", "hands": {"left": "持韁繩", "right": "empty"}, "held_props": ["黑馬"], "injuries": [], "wardrobe_damage": [], "gaze": "前方"}}
- Scene versions already in force: v2 (獵犬咬盾，盾面裂紋自鷹徽左翼擴大至兩寸), v3 (河谷斷橋登場：西段完整橋板、中段裂板平整只有裂紋、缺口下主樑、東段橋板，南側橋索完整、北側橋索磨損) - use these versions' framing images
- Attach the character sheets again for this segment, plus the framing images of every shot in it.

## Order of work
0. package-check; compare storyboard text with the state cards (plan-check pass does not mean the content is right)  1. claim  2. set-state, check this segment's reference images (SKILL.md 2.1)  3. make-prompt  4. generate once  5. muse-output-check  6. cut-check --plan / qc-sheet / drift-sheet  7. QC report  8. handoff  9. handoff-bundle (increment), or check the shared drive shows the new files, then tell the next person
