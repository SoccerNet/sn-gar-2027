# Group Activity Recognition challenge rules

📅 **Submission deadline:** April 25, 2027, 23:59 Anywhere on Earth (AoE; UTC−12).

Submissions predict one of the ten SoccerNet-GAR group activity classes for each test clip. Pixel, position, and combined-input methods share **one leaderboard**, ranked by balanced accuracy.

Each team may submit up to **five times per day**. A team's best valid submission appears on the leaderboard. Equal balanced-accuracy scores share the same rank.

Any external training data, pretrained model, and local or remote model/API service may be used, provided every resource is fully disclosed. External datasets, model weights, and model/API implementations must be publicly available under open licenses, with the code and configuration needed to reproduce the submitted predictions. Teams must report the source URLs, licenses, versions or revisions, checkpoints, prompts where applicable, and inference settings. Closed-source or API-only systems that cannot be independently reproduced are not eligible. There is no modality-specific eligibility restriction or separate modality track. The same input restrictions apply to locally run models and hosted services.

## Permitted Inputs

For each prediction, use only the supplied video frames and/or tracking for that clip. You may use its full temporal window, player and ball coordinates, tracking validity, and player roles (`position` and `positionGroup`). You may use track identifiers and team grouping to follow players within the clip.

Do not use `game_event_type`, `possession_event_type`, event IDs, or fields that identify the annotated actor, such as the top-level `player_name`, `player_id`, and `team_id`. Do not use match IDs, annotated acting teams, or absolute event timestamps as prediction features. You may derive clip-relative timing from frame timestamps and use sample IDs to load clips, align their modalities, and submit predictions.

## Independent Inference and Test Labels

Classify each clip independently. Do not use other test clips, their order or timing, their metadata, or predictions made for them. You may batch clips for efficiency if each prediction depends only on its own clip.

The challenge evaluates on the existing SoccerNet-GAR test split. Use test clips only for inference and their labels only to score fixed predictions. Do not use test examples or annotations for training, validation, tuning, or model selection, including when they appear in an external source. Do not look up information about a test event in match records, online sources, or local databases to make a prediction.

Final submissions must include the code, weights, and configuration needed to reproduce predictions. Teams must disclose the input fields and external resources they used. Organizers will review the full inference pipeline before confirming the final rankings.

Follow the [dataset access terms](https://huggingface.co/datasets/OpenSportsLab/SoccerNet-GAR) and do not redistribute protected video or tracking data. The [evaluation guide](evaluation/README.md) defines the prediction file and scoring metric.
