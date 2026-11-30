# WasteValu — Adaption VLM fine-tune dataset (images)

1,000 waste photos for fine-tuning a small vision-language model on Adaption
(SLAY HACKS WasteValu submission, Devpost #1319025). Each photo pairs with a
row in `../adaption-dataset/manifest.jsonl` (question/answer, English).

Sources: TrashNet (MIT), TrashBox (CC BY 4.0), RealWaste (CC BY-NC-SA 4.0).
Resized: max 512 px longest side, JPEG quality 80. Per-class: metal 182,
plastic 182, glass 182, cardboard 182, paper 90, organic 91, e-waste 91.
