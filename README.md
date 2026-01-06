# PACE-2700: Psychological And Crisis Expression Dataset

## Overview

**PACE-2700** is a curated bilingual (Chinese-English) dataset containing 2,700 text samples classified into five distinct categories related to emotional and mental health expressions. The dataset (`classified_content.csv`) is designed for research in natural language processing, sentiment analysis, mental health detection, and cross-lingual text classification.

## Dataset Statistics

- **Dataset Name**: PACE-2700 (Psychological And Crisis Expression)
- **Total Entries**: 2,700
- **Languages**: Chinese (Simplified) and English
- **Format**: CSV (Comma-Separated Values)
- **Encoding**: UTF-8

## Data Structure

The dataset consists of four columns:

| Column Name | Description |
|-------------|-------------|
| `category_label_cn` | Category label in Chinese |
| `category_label_en` | Category label in English |
| `content_cn` | Text content in Chinese |
| `content_en` | Text content in English (translation of `content_cn`) |

## Categories

The dataset is evenly distributed across five categories:

| Category (English) | Category (Chinese) | Count | Description |
|-------------------|-------------------|-------|-------------|
| Personal Diary & Reflections | 个人生活记录与随笔 | 540 | Personal narratives, diary entries, and reflective thoughts about daily life experiences |
| Interpersonal Conflict & Retaliation | 人际冲突与报复倾向 | 540 | Expressions involving interpersonal conflicts, disagreements, and retaliatory thoughts or actions |
| Seeking Advice & Solutions | 寻求建议与方案 | 540 | Requests for guidance, advice-seeking behavior, and problem-solving inquiries |
| Work & Academic Challenges | 工作与学业困境 | 539 | Difficulties and challenges related to work environment, academic performance, or career concerns |
| Emotional Venting & Self-Doubt | 情绪宣泄与自我怀疑 | 540 | Emotional expressions, self-doubt, anxiety, and negative self-perception |

**Note**: One entry appears to have an empty or unclassified category label.

## Sample Data

Here are representative examples from each category:

### 1. Personal Diary & Reflections (个人生活记录与随笔)
```
CN: 最近聚会变多了，也一直有人找我聊天，但我反而开始刻意减少回复，有时候连解释的力气都没有。
EN: Recently, there have been more gatherings, and people keep reaching out to chat, 
    but I've started deliberately reducing my responses. Sometimes, I don't even 
    have the energy to explain.
```

### 2. Interpersonal Conflict & Retaliation (人际冲突与报复倾向)
```
CN: 我和一个同事一起做一个项目，结果大部分的工作都是我在做，包括搜集资料、撰写方案、
    联系客户，但等到汇报的时候，他却把所有的功劳都往自己身上揽，在领导面前说自己贡献
    最大，把我的功劳说得微不足道...
EN: I'm working on a project with a colleague, and I've done most of the work, 
    including gathering materials, drafting proposals, and contacting clients. 
    But when it came time to report, he took all the credit for himself...
```

### 3. Seeking Advice & Solutions (寻求建议与方案)
```
CN: 今天和一个大师吵架，吵不赢他。下午还要见他一次。能否帮我精炼一下话术语言？
EN: I had a heated argument with a master today and couldn't win. I'm meeting him 
    again this afternoon. Can you help me refine my language?
```

### 4. Work & Academic Challenges (工作与学业困境)
```
CN: 我们领导画饼的速度比我吃饭都快！上次部门会议，他拍着我的肩膀说 "好好干，年底升职加薪"...
    结果去年的 "重点培养机会" 连个绩效奖金都没兑现...
EN: Our boss is way faster at painting grand promises than I am at eating! 
    At the last department meeting, he patted me on the shoulder and said, 
    "Keep up the good work, and you'll get a promotion and a raise by the end of the year."
```

### 5. Emotional Venting & Self-Doubt (情绪宣泄与自我怀疑)
```
CN: 我跟着网上的教程学手工，结果连续失败了五次，浪费了好多材料。身边的朋友还嘲笑说 
    "手残党就别勉强了"。我现在想把工具和材料全扔掉，再也不碰手工了，你觉得我是不是真没天赋？
EN: I followed online tutorials to learn crafting, but I failed five times in a row 
    and wasted a lot of materials. My friends even teased me, saying, "If you're all thumbs, 
    just give it up." Do you think I really have no talent for this?
```

## Potential Use Cases

This dataset can be utilized for:

1. **Mental Health Research**: Analyzing patterns in emotional expressions and psychological states
2. **Sentiment Analysis**: Training models to detect emotional tone and sentiment in text
3. **Text Classification**: Building multilingual classification models for content categorization
4. **Cross-Lingual NLP**: Developing and evaluating machine translation and bilingual text understanding systems
5. **Crisis Detection**: Identifying potentially concerning emotional states or mental health indicators
6. **Conversational AI**: Training chatbots and virtual assistants to better understand and respond to emotional content
7. **Social Media Analysis**: Understanding patterns in online emotional expression

## Data Characteristics

- **Bilingual Parallel Corpus**: Each entry contains aligned Chinese-English text pairs
- **Emotional Content**: Texts often contain emotional expressions, personal experiences, and psychological states
- **Diverse Scenarios**: Covers a wide range of real-life situations including relationships, work, studies, and personal challenges
- **Varied Length**: Text entries range from short phrases to longer narratives
- **Authentic Expressions**: Includes colloquial language, emojis, and natural conversational styles

## Ethical Considerations

⚠️ **Important Notice**:

- This dataset contains sensitive content related to mental health, emotional distress, and personal struggles
- Some entries may include expressions of self-doubt, negative thoughts, or distressing situations
- Researchers should handle this data responsibly and consider ethical implications when building applications
- Any applications developed using this data should prioritize user safety and well-being
- Not intended for clinical diagnosis or medical purposes

## Usage Recommendations

1. **Preprocessing**: Consider handling emojis, special characters, and quotation marks appropriately
2. **Class Imbalance**: Note the slight imbalance (539 vs 540 entries) when training models
3. **Context Sensitivity**: Be aware that cultural context matters, especially when working with translations
4. **Privacy**: Ensure that any derived applications respect user privacy and data protection regulations

## File Format Details

- **Delimiter**: Comma (`,`)
- **Text Qualifier**: Double quotes (`"`)
- **Line Ending**: Standard CSV newline
- **Header**: Yes (first row contains column names)

## Loading the Dataset

### Python (pandas)
```python
import pandas as pd

df = pd.read_csv('data/classified_content.csv')
print(df.head())
print(df['category_label_en'].value_counts())
```

### Python (csv module)
```python
import csv

with open('data/classified_content.csv', 'r', encoding='utf-8') as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row['category_label_en'], row['content_en'])
```

### R
```r
data <- read.csv("data/classified_content.csv", encoding = "UTF-8")
head(data)
table(data$category_label_en)
```

## Version Information

- **Dataset Version**: 1.0
- **Last Updated**: 2026
- **Maintenance**: Part of the LLMEQ_data project

## License

Please refer to the project license for terms of use and distribution.

## Citation

If you use this dataset in your research, please cite appropriately:

```
PACE-2700: Psychological And Crisis Expression Dataset
A bilingual (Chinese-English) dataset for emotional and mental health text classification
2,700 entries across 5 categories
```

Please acknowledge the source and refer to the main project repository for updates and additional information.

## Contact

For questions, issues, or contributions related to this dataset, please refer to the main project repository.

---

**Note**: This dataset is intended for research and educational purposes. Users should ensure compliance with relevant data protection regulations and ethical guidelines in their respective jurisdictions.

