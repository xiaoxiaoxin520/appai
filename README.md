# appai

角色卡仓库（chara_card_v2）。

- `characters/`：角色卡 json + 同名封面 jpg（1080×1920）
- `groups/`：群聊 json + 同名封面 jpg，字段为 title / intro / cover / world / members
- `latest.json`：首页「最近上线」名单，names 里写卡内 `data.name`

json 结构：`{"spec":"chara_card_v2","spec_version":"2.0","data":{...}}`，
data 12 字段顺序：name, description, personality, scenario, first_mes, mes_example,
system_prompt, post_history_instructions, creator_notes, tags, alternate_greetings, stories。

台词格式：动作行 `（……）`，空行，台词行，台词不包裹任何符号。
