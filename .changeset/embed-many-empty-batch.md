---
'ai': patch
---

fix(ai): skip the embedding provider call in `embedMany` for an empty batch when the model has no finite batch limit
