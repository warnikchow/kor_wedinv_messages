# KorWedInv: A suite of conventional korean wedding invitation messages

A linguistically annotated corpus of Korean wedding invitation messages (`청첩장`) with phrase-level speech act annotations and message-level request type classifications.

## Overview

KorWedInv is a dataset of 428 Korean wedding invitation messages collected from three commercial wedding invitation service providers. Each message is segmented into phrases and annotated with speech act labels by Korean L1 speakers. Annotations were adjudicated through a voting / re-annotation workflow.

The dataset is intended for research in:

- Korean discourse analysis and pragmatics
- Speech act classification and segmentation
- Formulaic and ritual language
- Genre-specific text generation
- Cross-cultural studies of invitation discourse

## Dataset Statistics

| | Count |
|---|---|
| Total messages | 428 |
| Total annotated chunks | 889 |
| Unique hashtags | 75+ |

### By provider

| Provider | Messages |
|---|---|
| `theirmood` | 207 |
| `toourguest` | 168 |
| `barunson` | 53 |

### By request type

| Request type | Messages |
|---|---|
| `indirect_request` | 219 |
| `no_request` | 116 |
| `direct_request` | 93 |

### Speech act distribution (chunk-level)

| Speech act | Count | % |
|---|---|---|
| `statement` | 473 | 53.2% |
| `suggestion` | 312 | 35.1% |
| `exclamation` | 93 | 10.5% |
| `greetings` | 11 | 1.2% |

### Message length

- Mean: 106 characters (range 24–213)
- Mean chunks per message: 2.08 (range 1–5)

## Data Schema

The dataset is provided as a single Excel file (`KorWedInv.xlsx`) with one worksheet, `Final Annotations`. Each row is a single wedding invitation message.

| Column | Type | Description |
|---|---|---|
| `provider` | string | Source provider (`theirmood`, `toourguest`, or `barunson`) |
| `hashtags` | JSON array of strings | Topical / stylistic tags assigned by the provider |
| `message` | string | The full text of the invitation |
| `split_message` | JSON array of strings | Phrase-level segmentation of `message` |
| `act_sequence` | JSON array of strings | Speech act label for each phrase (parallel to `split_message`) |
| `split_length` | JSON array of integers | Character length of each phrase (parallel to `split_message`) |
| `request_type` | string | Message-level invitation type |
| `request_portion` | float | Proportion of the message that consists of `suggestion` chunks |
| `decision` | string | Annotation provenance label |

The arrays in `split_message`, `act_sequence`, and `split_length` are parallel: the *i*-th element of each array describes the same phrase.

## Annotation Scheme

### Speech acts (chunk-level)

| Label | Description | Example |
|---|---|---|
| `statement` | Declarative statement about the couple, their commitment, or the event | `여기 한 쌍의 젊음이 아름다운 백년해로의 가약을 맺고자 합니다.` |
| `suggestion` | Invitation, request for blessing/attendance, or polite directive toward the addressee | `귀한 발걸음으로 새 인생을 출발하는 저희 두 사람의 앞날을 가까이서 축복해 주시기 바랍니다.` |
| `exclamation` | Poetic / emotional expression, quoted poetry, scripture, film line, or evocative imagery | `사람이 온다는 건 실은 어마어마한 일이다. ... - 정현종, '방문객'` |
| `greetings` | Formulaic salutations, benedictions, closing thanks, or wishes addressed to the guest | `감사합니다.` / `여러분의 축복에 깊이 감사드립니다.` / `주님의 이름으로 문안드립니다.` |

### Request type (message-level)

| Label | Description |
|---|---|
| `direct_request` | Contains explicit invitation language requesting attendance (e.g., `오셔서`, `참석하시어`, `함께해 주세요`) |
| `indirect_request` | Conveys invitation through requests for blessing, witnessing, or shared joy without explicit attendance directive |
| `no_request` | No invitation function — narrative, scripture, or poetry intended as the message body without a guest-facing request |

### `request_portion`

A numeric ratio in [0, 1] computed as the total character length of `suggestion` chunks divided by the total character length of all chunks. It quantifies how much of a message is dedicated to the invitation/request function.

- Messages labeled `no_request` have `request_portion = 0.0`.
- The dataset mean is approximately 0.20.

### `decision`

Tracks the annotation workflow status of each instance:

| Label | Description |
|---|---|
| `voted` | Final label arrived at through inter-annotator voting / consensus |
| `re-annotated` | Re-segmented and re-labeled after disagreement |
| `re-labeled` | Speech act label(s) revised while keeping the original segmentation |

## Example

```text
provider:        toourguest
hashtags:        ["정중한", "최다 선택"]
message:         오늘이 있기까지 많은 사랑과 관심을 기울여 주신 친지분들을 모시고, 여기 한 쌍의 젊음이
                 아름다운 백년해로의 가약을 맺고자 합니다. 귀한 발걸음으로 새 인생을 출발하는 저희 두 사람의
                 앞날을 가까이서 축복해 주시기 바랍니다.
split_message:   ["오늘이 있기까지 많은 사랑과 관심을 기울여 주신 친지분들을 모시고, 여기 한 쌍의 젊음이
                  아름다운 백년해로의 가약을 맺고자 합니다. ",
                  "귀한 발걸음으로 새 인생을 출발하는 저희 두 사람의 앞날을 가까이서 축복해 주시기 바랍니다."]
act_sequence:    ["statement", "suggestion"]
split_length:    [60, 47]
request_type:    indirect_request
request_portion: 0.4080
decision:        voted
```

## Usage

### Loading the dataset (Python)

```python
import pandas as pd
import json

df = pd.read_excel("KorWedInv.xlsx", sheet_name="Final Annotations")

# Parse JSON-encoded list columns
for col in ["hashtags", "split_message", "act_sequence", "split_length"]:
    df[col] = df[col].apply(json.loads)

print(f"Loaded {len(df)} messages")
print(df.iloc[0])
```

### Iterating over phrase-level annotations

```python
for _, row in df.iterrows():
    for phrase, act, length in zip(row["split_message"],
                                    row["act_sequence"],
                                    row["split_length"]):
        # phrase: str, act: speech act label, length: char count
        ...
```

### Filtering examples

```python
# All direct invitations from toourguest
direct = df[(df["provider"] == "toourguest") &
            (df["request_type"] == "direct_request")]

# Messages containing exclamation chunks (poetry / quotes)
poetic = df[df["act_sequence"].apply(lambda acts: "exclamation" in acts)]
```

## Hashtag Reference

Hashtags are assigned by the original providers and reflect tone, theme, occasion, or style. They are not part of the annotation effort. A non-exhaustive selection:

| Category | Examples |
|---|---|
| Tone / register | `정중한`, `다정한`, `간결한`, `캐주얼`, `격식`, `예의바른`, `포근한`, `진지`, `위트`, `로맨틱` |
| Genre / source | `시`, `사랑시`, `시집`, `명언`, `명대사`, `영화`, `디즈니`, `종교` |
| Season / month | `봄`, `여름`, `가을`, `겨울`, `2월`, `9월`, `단풍`, `햇살` |
| Theme | `사랑`, `인연`, `운명`, `만남`, `재회`, `동행`, `첫걸음`, `영원한사랑`, `오랜사랑`, `장거리`, `소개팅`, `친구에서`, `우주`, `별` |
| Function | `초대`, `인사말`, `계절인사`, `감사`, `축하`, `축복`, `고백`, `언약`, `결실` |
| Length / format | `긴글`, `짧은`, `일반문구`, `복사` |
| Audience | `혼주`, `최다 선택` |

## Citation

If you use this dataset in your research, please cite:

```bibtex
@inproceedings{cho2026korwedinv,
  title  = {The Speech Act of Korean Wedding Invitation: On "Cheongcheop" Card},
  author = {Won Ik Cho and Geunhye Kim},
  booktitle = {Proceedings of The 3rd East Asian Pragmatics Conference (EAPC2026)},
  year   = {2026},
}
```

## License

Note that the underlying invitation texts originate from [`theirmood`](https://theirmood.com/message-guide), [`toourguest`](https://my.toourguest.com/home/thanks-note), and [`barunson`](https://www.barunsoncard.com/Guide/Greeting/), thus the license also follows their terms of use. 
