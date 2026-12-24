# ይዘት (ለ public repo)
`manifest.json` እና `hymns.json` በአንድ ፎልደር ይቀመጣሉ። ፈቃድ የተገኘባቸውን መዝሙሮች ብቻ ጫን።

`hymns.json` ውስጥ የአንድ መዝሙር ቅርጽ (`id`፦ ፊደል፣ ቁጥር፣ _ ወይም -)፦

    {"id": "h001", "title": "ርዕስ", "category": "ምድብ",
     "audioUrl": "https://.../h001.mp3", "lyrics": "ግጥም\nሁለተኛ መስመር"}

`courses.json` ቅርጽ (በመምህር የተረጋገጠ ይዘት ብቻ)፦

    {"schema": 1,
     "lessons": [{"id": "l001", "title": "ርዕስ", "category": "ምድብ", "body": "ጽሑፍ"}],
     "glossary": [{"term": "ቃል", "meaning": "ትርጉም"}],
     "qa": [{"question": "ጥያቄ", "answer": "መልስ"}],
     "plan": ["l001"]}
