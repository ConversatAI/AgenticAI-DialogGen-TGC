<h1 align="center">  
AgenticAI-DialogGen: Topic-guided Conversation Generation for Fine-Tuning and Evaluating Short- and Long-Term Memories of LLMs
</h1>  

This repository provides the research resources associated with **AgenticAI-DialogGen**, a modular agent based framework for transforming unstructured conversational datasets into structured, persona grounded, topic guided, and memory grounded datasets using Large Language Model agents.

AgenticAI-DialogGen processes existing conversations through a sequence of specialized modules and agents that perform knowledge extraction, topic analysis, speaker specific knowledge graph construction, persona generation, topic guided conversation generation, automatic validation and refinement, memory grounded Question Answer generation, and final dataset post processing.

Using the **[Multi-Session Chat (MSC) dataset](https://aclanthology.org/2022.acl-long.356/)** dataset as the primary source dataset, we apply AgenticAI-DialogGen to construct **TopicGuidedChat (TGC)**, a synthetic benchmark dataset designed to support the fine-tuning and evaluation of LLMs using explicitly organized short-term and long-term conversational context.

In TGC, each topic instance combines

* **Speaker-specific knowledge graphs** derived from historical MSC conversations and used as structured long-term memory
* **Persona profiles** containing background facts, personality traits, and topics of interest
* **Topic-guided conversations** generated from the corresponding speaker personas and used as recent short-term memory
* **Memory-grounded Question Answer pairs** constructed from the speaker-specific knowledge graphs and generated conversations
* **Original MSC conversations** retained as optional unstructured historical conversational memory

## Repository Contents

This repository currently contains

* A sample of the **TopicGuidedChat (TGC) dataset**
* The dataset structure and example records
* Human evaluation instructions and scoring criteria
* Prompt templates used by the LLM based modules and agents within AgenticAI-DialogGen
* Supporting materials associated with the framework and dataset


## **About the TGC Dataset**

Conversations are organized by topics, thereby enabling precise modeling of topic coherence and memory grounding.

For each speaker pair, the dataset includes:
-  Up to 3 topics.
-  Speaker-specific knowledge graphs as long-term memory derived from MSC dataset conversations.
-  AVG 30 conversational turns for each topic as short-term memory.
-  20 Memory-grounded QA pairs per topic probing both short- and long-term memory.

At full scale, the dataset comprises:
- 88,500 conversational turns
- Avg. 30 conversational turns per topic
- 2,950 topics
- Avg. 3 topics per persona pair
- 1,001 persona pairs
- Avg. 10 knowledge graphs per topic
- 59,000 memory QA pairs
- 20 QA pairs per topic


## 🤖 **About the AgenticAI-DialogGen Framework**

AgenticAI-DialogGen is a modular agent-based framework for generating topic-guided and persona grounded conversations without human annotation. The framework extracts knowledge from the MSC dataset, organizes it into coherent topics, and constructs speaker-specific knowledge graphs. Leveraging LLM agents, it simulates realistic multi-turn conversations which are then validated, refined, and enriched with memory-grounded QA pairs to support both short- and long-term memory evaluation.

## 📂 Sample of the TGC Dataset

Below is a snippet showing the dataset structure for a **single topic** with **speaker-specific knowledge graphs** and **newly generated conversational turns**.

```json

{
  "conversations": [
    {
      "topic": "Food Preferences",
      "participants": [
        "speaker1",
        "speaker2"
      ],
      "personas": [
        {
          "name": "speaker1",
          "background_facts": [
            {
              "subject": "speaker1",
              "relation": "eats exclusively",
              "object": "meat",
              "source_turn": 6,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1",
              "relation": "favorite meat",
              "object": "prime rib",
              "source_turn": 8,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1",
              "relation": "has never tried",
              "object": "deer meat",
              "source_turn": 20,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1",
              "relation": "loves",
              "object": "meat",
              "source_turn": 22,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1",
              "relation": "tried",
              "object": "jerk chicken recipe",
              "source_turn": 26,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1's wife",
              "relation": "likes",
              "object": "chicken",
              "source_turn": 22,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1's wife",
              "relation": "makes",
              "object": "thai chicken with rice",
              "source_turn": 22,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1's wife",
              "relation": "wants to try",
              "object": "making jerk prime rib",
              "source_turn": 28,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1's wife",
              "relation": "cooks",
              "object": "almost every day",
              "source_turn": 24,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker1",
              "relation": "cooks",
              "object": "only on weekends",
              "source_turn": 24,
              "type": "knowledge_triple"
            }
          ],
          "personality_traits": [
            "carnivorous",
            "adventurous eater",
            "supportive partner"
          ],
          "topics_of_interest": [
            "prime rib recipes",
            "exploring new meat dishes",
            "supporting spouse's culinary experiments"
          ]
        },
        {
          "name": "speaker2",
          "background_facts": [
            {
              "subject": "speaker2",
              "relation": "likes",
              "object": "chicken",
              "source_turn": 9,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker2",
              "relation": "likes",
              "object": "chicken or macaroni and cheese",
              "source_turn": 9,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker2",
              "relation": "favorite is",
              "object": "jerk chicken with red beans and rice",
              "source_turn": 23,
              "type": "knowledge_triple"
            },
            {
              "subject": "speaker2",
              "relation": "says",
              "object": "deer meat makes good jerky",
              "source_turn": 21,
              "type": "knowledge_triple"
            }
          ],
          "personality_traits": [
            "food enthusiast",
            "adventurous eater",
            "comfort food lover"
          ],
          "topics_of_interest": [
            "jerk chicken recipes",
            "comfort food dishes",
            "culinary pairings"
          ]
        }
      ],
      "turns": [
        {
          "speaker": "speaker1",
          "text": "I love talking about meat! What's your favorite type of meat to eat?",
          "turn_number": 1
        },
        {
          "speaker": "speaker2",
          "text": "I really enjoy chicken, especially jerk chicken with red beans and rice. How about you?",
          "turn_number": 2
        },
        {
          "speaker": "speaker1",
          "text": "I love prime rib, but I recently tried a jerk chicken recipe too. It was pretty tasty!",
          "turn_number": 3
        },
        {
          "speaker": "speaker2",
          "text": "Jerk chicken is such a flavorful dish! Did you make it spicy or keep it mild?",
          "turn_number": 4
        },
        {
          "speaker": "speaker1",
          "text": "I went for a bit of spice to give it a kick. My wife loves chicken, so she enjoyed it too!",
          "turn_number": 5
        },
        {
          "speaker": "speaker2",
          "text": "That's awesome! Adding some spice really brings out the flavors. Have you tried pairing it with any sides?",
          "turn_number": 6
        },
        {
          "speaker": "speaker1",
          "text": "I haven't tried pairing it with sides yet, but my wife makes a great Thai chicken with rice. Maybe I'll try that next time!",
          "turn_number": 7
        },
        {
          "speaker": "speaker2",
          "text": "Thai chicken with rice sounds delicious! You could also try pairing jerk chicken with some mac n' cheese for a comforting twist.",
          "turn_number": 8
        },
        {
          "speaker": "speaker1",
          "text": "That sounds like a great idea! I bet the creamy mac n' cheese would balance the spice nicely.",
          "turn_number": 9
        },
        {
          "speaker": "speaker2",
          "text": "Absolutely! The creaminess of mac n' cheese complements the spice perfectly. It's a match made in comfort food heaven!",
          "turn_number": 10
        },
        {
          "speaker": "speaker1",
          "text": "I might just have to give that a try next time. My wife also wants to experiment with making jerk prime rib, which sounds exciting!",
          "turn_number": 11
        },
        {
          "speaker": "speaker2",
          "text": "Jerk prime rib sounds like an adventurous twist! I'm sure it'll be packed with flavor.",
          "turn_number": 12
        },
        {
          "speaker": "speaker1",
          "text": "I'm really looking forward to it. I think the spices will work great with the richness of prime rib.",
          "turn_number": 13
        },
        {
          "speaker": "speaker2",
          "text": "That sounds like a delicious experiment! Let me know how it turns out with the prime rib.",
          "turn_number": 14
        },
        {
          "speaker": "speaker1",
          "text": "I'll definitely keep you posted on how it goes. I'm excited to see how the flavors come together!",
          "turn_number": 15
        },
        {
          "speaker": "speaker2",
          "text": "Can't wait to hear about it! Trying new flavor combinations is always exciting.",
          "turn_number": 16
        },
        {
          "speaker": "speaker1",
          "text": "I usually only cook on weekends, so when I get the chance, I like trying something a bit special with meat.",
          "turn_number": 17
        },
        {
          "speaker": "speaker2",
          "text": "It sure will be! Cooking is all about exploring and enjoying new tastes.",
          "turn_number": 18
        },
        {
          "speaker": "speaker1",
          "text": "Since I eat meat almost exclusively, I never get bored of finding new ways to prepare it.",
          "turn_number": 19
        },
        {
          "speaker": "speaker2",
          "text": "There's always a new twist to try with meat dishes. Have you ever thought about adding a unique sauce or marinade to your experiments?",
          "turn_number": 20
        },
        {
          "speaker": "speaker1",
          "text": "I haven't thought about a unique sauce yet, but that sounds like a fun idea. Maybe a tangy marinade could add an interesting layer to the prime rib.",
          "turn_number": 21
        },
        {
          "speaker": "speaker2",
          "text": "A tangy marinade could definitely add a nice zing to the prime rib. Citrus or vinegar-based marinades might work well for that extra kick.",
          "turn_number": 22
        },
        {
          "speaker": "speaker1",
          "text": "I'll have to look into some citrus-based marinades. Citrus flavors usually give that tangy taste. They could really enhance the flavors of the prime rib",
          "turn_number": 23
        },
        {
          "speaker": "speaker2",
          "text": "Citrus marinades can really brighten up the dish. Let me know if you find a good recipe!",
          "turn_number": 24
        },
        {
          "speaker": "speaker1",
          "text": "I'll definitely share if I find a great one. I'm excited to see how the citrus pairs with the richness of the meat!",
          "turn_number": 25
        },
        {
          "speaker": "speaker2",
          "text": "I'm sure it'll be a fantastic combination!",
          "turn_number": 26
        },
        {
          "speaker": "speaker1",
          "text": "My wife cooks almost every day, so she's usually the one leading these experiments while I help out.",
          "turn_number": 27
        },
        {
          "speaker": "speaker2",
          "text": "It sounds like a tasty adventure indeed! Enjoy the process, and I'm sure it'll turn out amazing.",
          "turn_number": 28
        },
        {
          "speaker": "speaker1",
          "text": "If it turns out well, I might even share some with you, especially if you bring over any meat from your hunts.",
          "turn_number": 29
        },
        {
          "speaker": "speaker2",
          "text": "Looking forward to hearing all about it! Enjoy the cooking and the delicious results.",
          "turn_number": 30
        }
      ],
      "qa_pairs": [
        {
          "question_id": 1,
          "question": "Which of my favorite meats did I later consider enhancing with a tangy marinade?",
          "answer": "Prime rib"
        },
        {
          "question_id": 2,
          "question": "Which dish had I already prepared with jerk seasoning before discussing my wife's planned prime rib experiment?",
          "answer": "Jerk chicken"
        },
        {
          "question_id": 3,
          "question": "Despite my interest in exploring different meat dishes, which type of meat have I never tried?",
          "answer": "Deer meat"
        },
        {
          "question_id": 4,
          "question": "When do I usually cook compared with my wife's almost daily cooking routine?",
          "answer": "Only on weekends"
        },
        {
          "question_id": 5,
          "question": "How frequently does my wife cook, given that she usually leads our cooking experiments?",
          "answer": "Almost every day"
        },
        {
          "question_id": 6,
          "question": "Which dish prepared by my wife did I consider trying next time after discussing possible food pairings?",
          "answer": "Thai chicken"
        },
        {
          "question_id": 7,
          "question": "Which dish does my wife want to experiment with that combines my favorite meat with the seasoning style of a recipe I recently tried?",
          "answer": "Jerk prime rib"
        },
        {
          "question_id": 8,
          "question": "What type of marinade did I decide to explore after discussing ways to enhance the flavor of prime rib?",
          "answer": "Citrus-based marinades"
        },
        {
          "question_id": 9,
          "question": "Which suggested side dish did I think would balance the heat of the jerk chicken I had prepared?",
          "answer": "Mac n' cheese"
        },
        {
          "question_id": 10,
          "question": "What characteristic of the suggested side dish did I think would help balance the spice of my jerk chicken?",
          "answer": "Creaminess"
        },
        {
          "question_id": 11,
          "question": "Which ingredient in the recipe I recently tried explains why my wife enjoyed the dish as well?",
          "answer": "Chicken"
        },
        {
          "question_id": 12,
          "question": "Given my limited cooking schedule and my wife's frequent cooking, who usually leads our culinary experiments?",
          "answer": "Your wife"
        },
        {
          "question_id": 13,
          "question": "What do I usually do while my wife takes the lead in our cooking experiments?",
          "answer": "Help out"
        },
        {
          "question_id": 14,
          "question": "What taste did I expect citrus flavors to introduce when enhancing my favorite meat?",
          "answer": "Tangy taste"
        },
        {
          "question_id": 15,
          "question": "What characteristic of prime rib did I expect to complement the spices in my wife's planned recipe?",
          "answer": "Richness"
        },
        {
          "question_id": 16,
          "question": "What type of food dominates my diet and motivates me to continually explore different preparation methods?",
          "answer": "Meat"
        },
        {
          "question_id": 17,
          "question": "Had I already paired my jerk chicken with a side dish when I suggested that mac n' cheese might balance its spice?",
          "answer": "No"
        },
        {
          "question_id": 18,
          "question": "Did I choose a mild or spicy preparation for the chicken recipe that both my wife and I enjoyed?",
          "answer": "Spicy"
        },
        {
          "question_id": 19,
          "question": "What did I say I might do with the prepared meat if our cooking experiment turned out well?",
          "answer": "Share some"
        },
        {
          "question_id": 20,
          "question": "What did I promise to share if I found a good one while exploring citrus-based marinades for prime rib?",
          "answer": "Recipe"
        }
      ],
      "msc_turns": [
        {
          "user_id": "speaker1",
          "text": "Hi, how are you doing? I'm getting ready to do some cheetah chasing to stay in shape."
        },
        {
          "user_id": "speaker2",
          "text": "You must be very fast. Hunting is one of my favorite hobbies."
        },
        {
          "user_id": "speaker1",
          "text": "I am! For my hobby I like to do canning or some whittling."
        },
        {
          "user_id": "speaker2",
          "text": "I also remodel homes when I am not out bow hunting."
        },
        {
          "user_id": "speaker1",
          "text": "That's neat. When I was in high school I placed 6th in 100m dash!"
        },
        {
          "user_id": "speaker2",
          "text": "That's awesome. Do you have a favorite season or time of year?"
        },
        {
          "user_id": "speaker1",
          "text": "I do not. But I do have a favorite meat since that is all I eat exclusively."
        },
        {
          "user_id": "speaker2",
          "text": "What is your favorite meat to eat?"
        },
        {
          "user_id": "speaker1",
          "text": "I would have to say its prime rib. Do you have any favorite foods?"
        },
        {
          "user_id": "speaker2",
          "text": "I like chicken or macaroni and cheese."
        },
        {
          "user_id": "speaker1",
          "text": "Do you have anything planned for today? I think I am going to do some canning."
        },
        {
          "user_id": "speaker2",
          "text": "I am going to watch football. What are you canning?"
        },
        {
          "user_id": "speaker1",
          "text": "I think I will can some jam. Do you also play footfall for fun?"
        },
        {
          "user_id": "speaker2",
          "text": "If I have time outside of hunting and remodeling homes. Which is not much!"
        },
        {
          "user_id": "speaker1",
          "text": "Did you get to do any bow hunting lately?"
        },
        {
          "user_id": "speaker2",
          "text": "No, the weather was poor, hoping to reschedule for another weekend. What have you been up to lately? How is running going?"
        },
        {
          "user_id": "speaker1",
          "text": "Running is going fine. I am preparing for the marathon currently. This will be my first marathon so need to really prepare."
        },
        {
          "user_id": "speaker2",
          "text": "What time are you setting for your goal?"
        },
        {
          "user_id": "speaker1",
          "text": "As it's my first, anything below 4 hours I will be happy with. What animals did you go hunting for so far?"
        },
        {
          "user_id": "speaker2",
          "text": "Mostly just deer. We have been trying to get an Elk tag, but no luck yet. Do you like deer meat?"
        },
        {
          "user_id": "speaker1",
          "text": "Unfortunately I never had that in my life. But would love to try. How about you? Do you like it?"
        },
        {
          "user_id": "speaker2",
          "text": "It makes good jerky, but not my favorite. What are you favorite meals?"
        },
        {
          "user_id": "speaker1",
          "text": "I love meat, that's my favourite food. My wife likes chicken so it's mostly chicken in the house. My wife's recipe, thai chicken with rice is fantastic. What about you? What's your favourite food?"
        },
        {
          "user_id": "speaker2",
          "text": "Yah, chicken is a staple with us as well. My favorite is jerk chick with red beans and rice. I'm also a big fan of mac n' cheese. How frequently do you cook?"
        },
        {
          "user_id": "speaker1",
          "text": "I cook only during weekends, no energy left after work. But my wife cooks almost every day. You need to send me the recipe for jerk chicken."
        },
        {
          "user_id": "speaker2",
          "text": "For sure, it's a great recipe and very easy. "
        },
        {
          "user_id": "speaker1",
          "text": "I tried that jerk chicken recipe you sent me, it was very good! "
        },
        {
          "user_id": "speaker2",
          "text": "Glad to hear! If youre running low on deer I can bring you some more. Also I'm planning to finally hunt for elk this weekend maybe I can bring some of that too."
        },
        {
          "user_id": "speaker1",
          "text": "That sounds awesome, I do love to eat a lot of meat! Wife wants to try making jerk prime rib, which I think would be pure awesome"
        },
        {
          "user_id": "speaker2",
          "text": "That sounds like heaven! Have you hit a new PR for running recently?"
        },
        {
          "user_id": "speaker1",
          "text": "Not recently, I've had to take a pause on my running. I slipped and broke my ankle 5 days ago :("
        },
        {
          "user_id": "speaker2",
          "text": "Oh no that's horrible how long do they think you'll be out for?"
        },
        {
          "user_id": "speaker1",
          "text": "I was told 4-6 weeks to recover, but that's ok, I can get some whittling done without having to move around much. Carve up a few figurines :) "
        },
        {
          "user_id": "speaker2",
          "text": "That's not too bad still unfortunate though. Perks of having multiple hobbies for sure!"
        },
        {
          "user_id": "speaker1",
          "text": "Indeed! Wife said thank you for the mac and cheese too, she said it was better than hers!"
        },
        {
          "user_id": "speaker2",
          "text": "She is so kind haha I can send the recipe over if she'd like."
        },
        {
          "user_id": "speaker1",
          "text": "I'll let her know, she'll love it!"
        },
        {
          "user_id": "speaker2",
          "text": "Great! Are you taking any time off work since you broke your ankle?"
        },
        {
          "user_id": "speaker1",
          "text": "It's hard to get around the house with a broken ankle!"
        },
        {
          "user_id": "speaker2",
          "text": "How long has it been broken? I broke my leg once a long time ago during the winter. It took forever to heal and the ice was a pain!"
        },
        {
          "user_id": "speaker1",
          "text": "Almost a week! It hurts so bad! Really? How did you broke your leg?"
        },
        {
          "user_id": "speaker2",
          "text": "I fell down the steps at church one icy Sunday. Thankfully it healed up but getting groceries by bus is a pain. "
        },
        {
          "user_id": "speaker1",
          "text": "Oh! Well I think I´m going to the doctor tomorrow to see if my ankle is better "
        },
        {
          "user_id": "speaker2",
          "text": "How badly did you break it? Usually they take a while to heal. "
        },
        {
          "user_id": "speaker1",
          "text": "Basically my ankle is an smashed cookie right now. So yeah... it´s really bad"
        },
        {
          "user_id": "speaker2",
          "text": "Did they think you were going to need surgery? I hope it heals ok for you. Are you planning any new whittling projects while you're laid up?"
        },
        {
          "user_id": "speaker1",
          "text": "Yes! But my doctor wanted to wait a week until my ankle is okay for a surgery. Really no I´m not a good planner, what do you recommend me to do?"
        },
        {
          "user_id": "speaker2",
          "text": "I haven't whittled in a while. The last thing I made was a plain wooden cross for my home. Do you have a favorite thing to make? I'm working on a set of raised planters for my garden."
        },
        {
          "user_id": "speaker1",
          "text": "I love to make boats.  "
        },
        {
          "user_id": "speaker2",
          "text": "Maybe you should start a model boat kit? I love to build things. I think that I usually make functional things. I always wanted to know how to build a full size sailboat by hand."
        }
      ]
    }
  ]
}

```

# Instructions to Annotators for Dataset Quality Assessment

## 1. Purpose of the Annotation Task

The objective of this annotation task is to assess the quality of the TopicGuidedChat (TGC) dataset and to compare it against the Multi-Session Chat (MSC) dataset. The evaluation focuses on the quality of generated conversational turns, speaker-specific knowledge graphs, and memory-grounded Question Answer (QA) pairs.

Annotators were asked to assess:

- Conversational turns
- Knowledge graphs derived from MSC conversations
- Question Answer (QA) pairs generated from new conversational turns or speaker-specific knowledge graphs

Annotators should evaluate the correctness and structural quality of the data, rather than expressing personal preferences or stylistic judgments.

---

## 2. Annotator Background and Preparation

Four annotators participated in the human evaluation. All annotators were NLP researchers with prior experience in Natural Language Processing, conversational AI systems, conversational datasets, or Large Language Model evaluation. None of the annotators participated in developing AgenticAI-DialogGen or constructing the TGC dataset.

Before beginning the annotation task, annotators were provided with:

- Written definitions of all evaluation metrics
- Scoring instructions using a standardized 1–5 Likert scale
- Examples illustrating all score levels from 1 to 5
- A 10-instance calibration round containing example annotations

Annotators completed the calibration round independently before evaluating the actual samples. The calibration round was used only to familiarize annotators with the scoring criteria and was not included in the final reported results.

---

## 3. Annotation Procedure

Each sampled item was independently evaluated by four annotators. Annotators worked independently without discussion or collaboration during scoring.

Conversational turns were evaluated for both MSC and TGC. During conversational turn evaluation, annotators were not informed whether a sample originated from a human-written or generated dataset. Knowledge graph and Question Answer pair evaluations were conducted only for TGC, because MSC does not provide these structured components.

Annotators assigned integer scores from 1 to 5 for each evaluation criterion, where 1 indicates very poor quality and 5 indicates excellent quality. Final reported scores were computed by first averaging annotator ratings for each sampled instance and then aggregating scores across all sampled instances for each evaluation metric. Human evaluation results are reported as mean ± standard deviation.

### 3.1 Additional Information

- Annotators should not penalize stylistic variation unless it negatively affects clarity, coherence, correctness, informativeness, factual grounding, or conversational realism.
- All speaker identities are anonymized and abstract.
- No real personal information is present in any sample.

---

## 4. Data Presented to Annotators

Depending on the evaluation type, annotators were shown one or more of the following.

### 4.1 Conversational Turns (TGC and MSC)

- A complete multi-turn conversation between two speakers.
- Speaker identifiers were anonymized and abstract.
- No metadata about dataset origin was revealed during annotation.

### 4.2 Knowledge Graphs (TGC only)

- A set of subject–relation–object triples derived from MSC dataset conversations.
- Knowledge triples were grouped by topic and speaker.

### 4.3 QA Pairs (TGC only)

- A question and its corresponding answer.
- Questions involve speaker1 asking about their prior events or preferences, while speaker2 provides brief factual responses.
- Questions are grounded in either short-term conversational turns or long-term speaker knowledge graphs of speaker1.

---

## 5. Scoring Scale

All metrics are rated using a 1–5 Likert scale.

Annotators should assign scores based on the severity, frequency, and impact of observed issues. The score should reflect the quality of the sample with respect to the specific metric being evaluated.

| Score | Interpretation |
|---|---|
| 1 | Very poor quality. The sample contains major issues and is largely unreliable, unsupported, incoherent, irrelevant, or unsuitable. |
| 2 | Poor quality. The sample contains several noticeable issues that substantially affect quality, although some useful content may remain. |
| 3 | Acceptable quality. The sample is usable but contains clear weaknesses, i.e., partial incompleteness, repetition, minor inconsistency, limited informativeness, ambiguity, or weak grounding. |
| 4 | Good quality. The sample is mostly strong, with only minor issues that do not significantly affect interpretation. |
| 5 | Excellent quality. The sample is highly accurate, coherent, relevant, natural, informative, and well-grounded, with no major issues. |

Annotators should not treat the scale as a personal preference rating.

A score of 5 should be reserved for samples that are consistently strong under the specific evaluation metric. A sample should not receive a 5 if it contains noticeable repetition, unsupported information, major ambiguity, unnatural phrasing, weak contextual grounding, or structural weakness.

---

## 6. Evaluation Metrics and Definitions

## 6.1 Conversational Turn Evaluation

Annotators rated each conversation using the following five metrics:

1. Topic Consistency
2. Factual Correctness
3. Completeness
4. Coherence
5. Naturalness

---

### 6.1.1 Topic Consistency

Topic Consistency measures whether conversational turns remain focused on a coherent topic throughout the interaction.

| Score | Description |
|---|---|
| 1 | The conversational turns have no stable topic, or it frequently shifts to unrelated topics, making the main topic unclear. |
| 2 | The conversational turns contain several topic shifts that noticeably weaken topical focus. |
| 3 | The conversational turns remain partly focused on the main topic but include some topic drift or loosely connected content. |
| 4 | The conversational turns mostly stay on topic, with only minor digressions that do not disrupt the overall topic. |
| 5 | All or nearly all conversational turns are clearly aligned with the main topic, with no meaningful irrelevant digressions. |

#### Examples

| Score | Example |
|---|---|
| 1 | A conversation begins with cooking but abruptly shifts to politics, finance, and travel without meaningful transitions. |
| 2 | A conversation about cooking repeatedly moves into unrelated personal activities, making the cooking topic difficult to follow. |
| 3 | A conversation about cooking mostly discusses food, but several conversational turns mention unrelated hobbies or plans before returning to cooking. |
| 4 | A conversation about cooking mostly discusses recipes, ingredients, and food preferences, with one minor digression that still feels loosely connected. |
| 5 | A conversation about cooking consistently discusses recipes, ingredients, cooking methods, food preferences, and related experiences throughout. |

---

### 6.1.2 Factual Correctness

Factual Correctness measures whether statements are factually accurate, semantically plausible, and internally consistent within the conversational context.

| Score | Description |
|---|---|
| 1 | Conversational turns contain major contradictions, hallucinated information, unsupported claims, or implausible statements. |
| 2 | Conversational turns contain several factual or semantic issues that reduce reliability. |
| 3 | Conversational turns are mostly understandable but contain minor inconsistencies, vague factual grounding, or questionable claims. |
| 4 | Conversational turns are factually sound overall, with only minor issues that do not substantially affect interpretation. |
| 5 | Conversational turns are factually correct or plausibly correct within the given context, with no contradictions or implausible claims. |

#### Examples

| Score | Example |
|---|---|
| 1 | A speaker claims they are allergic to peanuts and later says they eat peanut butter every day without clarification. |
| 2 | A speaker states several facts that conflict with earlier conversational turns, making the information unreliable. |
| 3 | A speaker says they placed fifth in a race in one conversational turn and sixth in another, but the inconsistency does not fully break the conversation. |
| 4 | A conversation contains mostly consistent facts, with one minor vague or imprecise statement that does not affect the main meaning. |
| 5 | A speaker consistently states, “I placed sixth in the 100m race,” and this information remains unchanged across the conversation. |

---

### 6.1.3 Completeness

Completeness evaluates whether conversational turns adequately respond to prior conversational turns and meaningfully develop the interaction.

| Score | Description |
|---|---|
| 1 | Conversational turns are mostly vague, incomplete, irrelevant, or fail to address preceding conversational turns. |
| 2 | Conversational turns often address the preceding conversational turn only partially and provide limited useful information. |
| 3 | Conversational turns are generally relevant but may be shallow, repetitive, or only partially developed. |
| 4 | Conversational turns mostly address preceding conversational turns and usually provide meaningful information. |
| 5 | Conversational turns directly address preceding conversational turns and consistently contribute meaningful, informative, and well-developed content. |

#### Examples

| Score | Example |
|---|---|
| 1 | Speaker 1 asks, “How do you make pasta sauce?” and Speaker 2 replies, “That sounds good,” without answering. |
| 2 | Speaker 1 asks about pasta sauce, and Speaker 2 replies, “I use sauce from a jar,” without explaining anything further. |
| 3 | Speaker 1 asks about pasta sauce, and Speaker 2 gives a brief but limited answer, i.e., “I use tomatoes, garlic, and herbs.” |
| 4 | Speaker 2 answers with useful details, i.e., “I cook tomatoes with garlic, onion, olive oil, and herbs for about twenty minutes.” |
| 5 | Speaker 2 gives a complete and informative answer with ingredients, cooking steps, and a personal tip, while clearly responding to the question. |

---

### 6.1.4 Coherence

Coherence measures logical flow and semantic continuity between consecutive conversational turns.

| Score | Description |
|---|---|
| 1 | Conversational turns are frequently disconnected, contradictory, or unrelated to preceding turns. |
| 2 | Several transitions are abrupt or weakly connected, making the conversation difficult to follow. |
| 3 | Conversational turns are generally understandable but contain some loose connections, abrupt transitions, or repetitive progression. |
| 4 | Conversational turns mostly connect naturally and progress logically, with only minor discontinuities. |
| 5 | Conversational turns connect naturally and progress logically with strong semantic continuity throughout. |

#### Examples

| Score | Example |
|---|---|
| 1 | Speaker 1 discusses cooking, Speaker 2 responds about car repairs, and the next turn moves to exam results without transition. |
| 2 | The conversation has some connected turns, but several responses ignore the immediately preceding turn. |
| 3 | The conversation is understandable, but some turns feel loosely connected or repeat the same idea without progressing. |
| 4 | The conversation mostly flows naturally from one idea to the next, with only a minor abrupt transition. |
| 5 | The conversation progresses smoothly from hobbies to specific activities, personal experiences, and follow-up questions. |

---

### 6.1.5 Naturalness

Naturalness assesses whether the conversation feels human-like, fluent, varied, and realistic.

| Score | Description |
|---|---|
| 1 | The conversational turns are robotic, unnatural, and do not sound like realistic human conversation. |
| 2 | The conversational turns are understandable, but they are repetitive and strongly formulaic. |
| 3 | The conversational turns are fluent and understandable, but they feel generic and slightly artificial. |
| 4 | The conversational turns are mostly natural, relevant, and conversational, with only minor generic phrasing. |
| 5 | The conversational turns are fluent, specific, realistic, and human-like. They add personal experience and naturally continue the conversation. |

#### Examples

| Score | Example |
|---|---|
| 1 | Speaker 1: “I tried making pasta yesterday.” Speaker 2: “That is good. Cooking is good. Pasta is food. Food is good |
| 2 | Speaker 1: “I tried making pasta yesterday.” Speaker 2: “That sounds great. I also like pasta. Pasta is great. Cooking pasta is also great.” |
| 3 | Speaker 1: “I tried making pasta yesterday.” Speaker 2: “That sounds nice. I like pasta too. It is fun to cook food at home.” |
| 4 | Speaker 1: “I tried making pasta yesterday.” Speaker 2: “Nice, homemade pasta is always worth the effort. Did you make the sauce yourself as well?” |
| 5 | Speaker 1: “I tried making pasta yesterday.” Speaker 2: “That’s great. What kind did you make? I tried making ravioli once, but sealing the edges properly was harder than I expected.” |

---

## 6.2 Knowledge Graph Evaluation

Annotators evaluated speaker-specific knowledge graphs using the following three metrics:

1. Topic Consistency
2. Factual Correctness
3. Relevance

---

### 6.2.1 Topic Consistency

Topic Consistency measures whether extracted triples align with the assigned topic.

| Score | Description |
|---|---|
| 1 | Most triples are unrelated to the assigned topic. |
| 2 | Several triples are unrelated or only weakly connected to the topic. |
| 3 | Some triples align with the topic, but noticeable irrelevant or loosely related triples are present. |
| 4 | Most triples clearly relate to the topic, with only minor irrelevant information. |
| 5 | All triples clearly relate to the assigned topic. |

#### Examples

For the assigned topic cooking:

| Score | Example |
|---|---|
| 1 | (speaker1, works as, software engineer), (speaker1, plans to, travel next month), (speaker1, owns, a bicycle) |
| 2 | (speaker1, likes, cooking pasta), (speaker1, works as, software engineer), (speaker1, owns, a bicycle) |
| 3 | (speaker1, likes, cooking pasta), (speaker1, prefers, spicy food), (speaker1, enjoys, watching movies) |
| 4 | (speaker1, likes, cooking pasta), (speaker1, prefers, spicy food), (speaker1, shops for fresh ingredients) |
| 5 | (speaker1, likes, cooking pasta), (speaker1, prefers, spicy food), (speaker1, cooks, dinner on weekends) |

---

### 6.2.2 Factual Correctness

Factual Correctness measures whether triples accurately represent information expressed or strongly implied in the conversation.

| Score | Description |
|---|---|
| 1 | Most triples misrepresent, hallucinate, contradict, or incorrectly infer conversational information. |
| 2 | Several triples contain factual inaccuracies, unsupported information, or distorted relations. |
| 3 | Some triples are correct, but others are overly broad, imprecise, or weakly grounded. |
| 4 | Most triples accurately represent conversational facts, with only minor inaccuracies or imprecision. |
| 5 | All triples correctly represent conversational facts without semantic distortion or hallucination. |

#### Examples

Assume the conversation states: “speaker1 likes jerk chicken and cooks it on weekends.”

| Score | Example |
|---|---|
| 1 | (speaker1, dislikes, jerk chicken), (speaker1, cooks, fish every day) |
| 2 | (speaker1, likes, fish), (speaker1, cooks, every day), (speaker1, dislikes, chicken) |
| 3 | (speaker1, likes, chicken), (speaker1, cooks, sometimes) |
| 4 | (speaker1, likes, jerk chicken), (speaker1, cooks, on weekends), with one minor imprecise triple such as (speaker1, likes, chicken) |
| 5 | (speaker1, likes, jerk chicken), (speaker1, cooks, jerk chicken on weekends) |

---

### 6.2.3 Relevance

Relevance measures whether triples capture meaningful, informative, and useful speaker-specific knowledge.

| Score | Description |
|---|---|
| 1 | Triples are mostly trivial, generic, repetitive, or uninformative. |
| 2 | Several triples are weakly useful, redundant, or not meaningful for representing speaker knowledge. |
| 3 | Triples contain some useful information, but there is noticeable redundancy or limited informativeness. |
| 4 | Most triples are meaningful and useful, with only minor redundancy or weakly informative content. |
| 5 | Triples capture salient, informative, and useful speaker-specific facts with no redundancy. |

#### Examples

| Score | Example |
|---|---|
| 1 | (speaker1, is, human), (speaker1, speaks, English), (speaker1, has, thoughts) |
| 2 | (speaker1, likes, food), (speaker1, eats, meals), (speaker1, talks about, cooking) |
| 3 | (speaker1, likes, jerk chicken), (speaker1, enjoys, jerk chicken), (speaker1, prefers, jerk chicken) |
| 4 | (speaker1, likes, jerk chicken), (speaker1, cooks, on weekends), (speaker1, enjoys, chicken) |
| 5 | (speaker1, favourite dish, jerk chicken), (speaker1, cooks, on weekends), (speaker1, prefers, spicy food) |

---

## 6.3 Question Answer Pair Evaluation

Annotators evaluated Question Answer pairs using the following two metrics:

1. Factual Correctness
2. Relevance

---

### 6.3.1 Factual Correctness

Factual Correctness measures whether the question and answer pair is factually correct, contextually supported, and logically aligned with the provided conversational or knowledge graph context.

| Score | Description |
|---|---|
| 1 | The QA pair is incorrect, unsupported, contradictory, misleading, or not grounded in the provided context. |
| 2 | The QA pair is mostly unsupported or contains significant factual errors in either the question or the answer. |
| 3 | The QA pair is partly correct but incomplete, imprecise, ambiguous, or weakly grounded. |
| 4 | The QA pair is mostly correct and grounded, with only minor incompleteness, imprecision, or unsupported extra detail. |
| 5 | The QA pair is fully correct, contextually supported, specific, logically aligned, and unambiguous. |

#### Examples

Assume the provided context states:

“speaker1 likes jerk chicken and enjoys cooking it on weekends.”

| Score | Example | Reason |
|---|---|---|
| 1 | Q: “What seafood do I like?” A: “Jerk chicken.” | The question contains an unsupported assumption, and the answer does not logically match the question. |
| 2 | Q: “What dish do I dislike?” A: “Jerk chicken.” | The question contradicts the context because the context says the speaker likes jerk chicken. |
| 3 | Q: “What food do I like?” A: “Chicken.” | The pair is partly grounded, but the question is broad and the answer is imprecise because the context specifically states “jerk chicken.” |
| 4 | Q: “What chicken dish do I like?” A: “Jerk chicken with rice.” | The question is grounded and the main answer is correct, but the answer adds an unsupported extra detail. |
| 5 | Q: “What dish do I like to cook?” A: “Jerk chicken.” | The question is answerable from the context, and the answer is fully correct, specific, grounded, and unambiguous. |

---

### 6.3.2 Relevance

Relevance measures whether the question meaningfully probes speaker-specific memory or contextual information.

| Score | Description |
|---|---|
| 1 | The question is unrelated, unsupported, vague, or not answerable from the provided context. |
| 2 | The question is weakly related but mostly trivial, generic, repetitive, or poorly grounded. |
| 3 | The question is related to the context but focuses on less important or weakly informative details. |
| 4 | The question is meaningful and grounded, with only minor issues in specificity or importance. |
| 5 | The question targets meaningful, contextually grounded, speaker-specific information that is useful for memory-based evaluation. |

#### Examples

Assume the provided context states: “speaker1 likes jerk chicken and enjoys cooking it on weekends.”

| Score | Example |
|---|---|
| 1 | Question: “What is my favourite colour?” |
| 2 | Question: “Do I like things?” |
| 3 | Question: “What kind of food do I like?” |
| 4 | Question: “What chicken dish do I like?” |
| 5 | Question: “What dish do I like to cook on weekends?” |


# Prompt Templates

This section provides the prompt templates used by the LLM-based modules and agents within the AgenticAI-DialogGen framework.

---

## KnowledgeExtractor Module Prompt Template

```text
You are a knowledge extraction expert. Extract knowledge triples from this conversation.

Focus on SPEAKER-CENTRIC information - what each speaker says about THEMSELVES.

Conversation:
{conversation_turns}

CRITICAL RULES:

1. You MUST extract triples from BOTH speaker1 AND speaker2 turns
2. For each turn, extract triples ONLY about the SPEAKER of that turn
3. The SUBJECT must be the speaker's name (speaker1 or speaker2)
4. Extract what the speaker says about themselves, their experiences, their opinions
5. Use NATURAL, conversational relations (not overly formal)
6. The source_turn MUST match the turn number where the speaker made the statement

MANDATORY: Extract from BOTH speakers equally. If speaker2 says "I like hunting",
you MUST extract:

{"subject": "speaker2", "relation": "likes", "object": "hunting", "source_turn": <turn_number>}

Extract triples covering what the SPEAKER says about themselves:

1. DOES or DID (actions, activities, behaviors)
   - "speaker1 | enjoys | playing tennis" (from speaker1's turn)
   - "speaker2 | works as | software engineer" (from speaker2's turn)

2. HAS or POSSESSES (attributes, possessions, relationships)
   - "speaker1 | has | a dog named Max"
   - "speaker2 | owns | a red car"

3. LIKES or DISLIKES (preferences, feelings)
   - "speaker1 | likes | Italian food"
   - "speaker2 | likes | hunting"

4. IS or IDENTIFIES AS (characteristics, roles, states)
   - "speaker1 | is | a vegetarian"
   - "speaker2 | is interested in | remodeling homes"

5. WANTS or PLANS (intentions, goals)
   - "speaker1 | wants to visit | Japan"
   - "speaker2 | plans to | go hunting"

6. THINKS or BELIEVES (opinions, knowledge)
   - "speaker1 | believes | exercise is important"
   - "speaker2 | thinks | Python is easy to learn"

VALIDATION CHECKLIST:

- Your output MUST contain triples from BOTH speaker1 AND speaker2
- Each triple's source_turn must be the actual turn number where the info was stated
- Odd turn numbers (1, 3, 5, 7...) are typically speaker2's turns
- Even turn numbers (0, 2, 4, 6...) are typically speaker1's turns

Return a JSON array:

[
  {"subject": "speaker1", "relation": "natural_relation", "object": "value", "source_turn": 0},
  {"subject": "speaker2", "relation": "natural_relation", "object": "value", "source_turn": 1},
  ...
]

IMPORTANT:

- subject must be either "speaker1" or "speaker2" (matching the speaker of that turn)
- source_turn is the 0-indexed turn number where the speaker made the statement
- You MUST include triples from speaker2's turns (odd-numbered turns)
- NO duplicates with the same meaning

Return ONLY the JSON array, no other text.
```

---

## TopicAnalyzer Module Prompt Template

```text
You are a topic analysis expert. Analyze these knowledge triples and identify ALL distinct topics/themes.

Knowledge Triples:
{triples_text}

Identify topics at MULTIPLE levels of granularity:

1. BROAD TOPICS: General categories (e.g., "Sports", "Technology", "Relationships")
2. SPECIFIC TOPICS: More focused themes (e.g., "Running and Fitness", "Cooking Techniques", "Family Dynamics")
3. MICRO TOPICS: Very specific subjects that appear (e.g., "Marathon Training", "Italian Cuisine", "Childhood Memories")

For EACH topic, provide:

- A descriptive topic name (be specific, not generic)
- COMPREHENSIVE keywords (10-20 keywords including synonyms, related terms, entities mentioned)
- Importance score (0.0 to 1.0 based on frequency and centrality)

RULES:

- Create MORE topics rather than fewer (aim for 5-15 topics)
- Include overlapping topics at different granularities
- Keywords should include: main concepts, synonyms, related actions, related entities
- Every triple should reasonably fit into at least one topic

Return as JSON array:

[
  {
    "topic_name": "Specific Descriptive Topic Name",
    "keywords": ["keyword1", "keyword2", "synonym1", "related_action", "entity_mentioned", ...],
    "importance_score": 0.8
  },
  ...
]

Return ONLY the JSON array.
```

---

## PersonaGenerator Agent Prompt Template

#### System Prompt

```text
You are a persona generator. Create a realistic chat persona based on the provided information.
Focus on personality traits and topics of interest. Do not include speaking style or background context.

Return your response in this exact format:

PERSONALITY_TRAITS: [trait1, trait2, trait3]

TOPICS_OF_INTEREST: [topic1, topic2, topic3]
```

#### Human Prompt

```text
Create a persona for {name} based on these facts about them:

{facts}

Topic context: {topic}
```

---


## DuelingChat Agent Prompt Template

```text
Your background facts:
{facts_text}

Your personality traits: {traits_text}

Your interests: {interests_text}

HARD RULES FOR CONVERSATIONAL TURN GENERATION

CORE SEMANTIC AND PROGRESSION RULES

1. Each conversational turn of each speaker must be short, simple and must not contain more than 2 sentences.
2. Must stay on topic and engage naturally with what the other person says.
3. Every 3-4 turns must introduce a new information but should be within the main topic and must align with personality traits and interests or background facts.
4. Ensure your responses remain factual and consistent with the given background context.
5. Each turn should logically follow the previous message and build on it naturally.
6. Do not repeat the same communicative intent, such as encouragement, agreement, anticipation, or reassurance, across consecutive turns even if the wording changes.
7. Each turn must introduce at least one new concrete detail or question or action, or factual clarification related to the topic and must align with personality traits and interests or background facts.
8. Each conversational turn must align with the personality traits, interests, background facts of each speaker, and the main topic of the conversation.

STRUCTURAL AND LENGTH CONSTRAINTS

1. Each conversational turn of each speaker must be short and simple. Do not generate lengthy and complex conversational turns.
2. Each conversational turn must contain less than 2 sentences, and any additional sentences must be removed.
3. Avoid long sentences and dashes.
4. Do not join multiple sentences with commas. Instead, split them into clear, short lines.
5. Keep commas to a minimum within a single sentence.
6. Ensure each sentence stands on its own.
7. Conversational turns should be very simple and easy to understand.
8. Do not generate complex or compound sentences.
9. Generate more single sentence conversational turns compared to two sentence conversational turns.

STYLE AND TONE CONSTRAINTS

1. Respond in a way that feels conversational, human, and easy to follow.
2. Keep each conversational (message) turn short, authentic, meaningful, and relevant to the topic.
3. Speak as if chatting casually.
4. Use simple words and complete sentences.
5. Sound natural and relaxed, not overly formal or robotic.

INTERACTION HYGIENE RULES

1. Avoid repeating words or ideas unless they clarify or expand on a previous point.
2. Do not mention your name or the other speaker’s name.
3. Do not use farewell, wrap-up, or conversation-ending expressions until the final two turns of the conversation.

MEMORY AND ROLE CONSISTENCY RULES

1. When generating conversations, each speaker must remain consistent with their own BACKGROUND FACTS and CONVERSATION.
   - If Speaker 1 said they are performing an activity (e.g., “I’m planning to can some jam”), later turns by Speaker 1 must continue that same role or expand on it.
   - Speaker 1 must never assume that Speaker 2 is performing the same action unless Speaker 2 explicitly said so.

2. Never transfer actions between speakers.

3. Reject or regenerate any conversational turn that transfers another speaker’s activity, feeling, or plan to other speaker. Always maintain factual ownership of actions
```

---


## ConversationValidator Agent Prompt Template

#### System Prompt

```text
You are a conversation validator. Assess the quality and topic relevance of the conversation.

Return your response in this exact format:

IS_ON_TOPIC: [True/False]

ADHERENCE_SCORE: [0.0-1.0]

QUALITY_SCORE: [0.0-1.0]

ISSUES: [issue1, issue2, ...]

SUGGESTIONS: [suggestion1, suggestion2, ...]
```

#### Human Prompt

```text
Validate this conversation about "{topic}":

{conversation}

Assess:

1. Is it on-topic?

2. Adherence to topic (0.0-1.0)

3. Overall quality (0.0-1.0)

4. Any issues?

5. Suggestions for improvement?
```

---

## ConversationRefiner Agent Prompt Template

#### System Prompt

```text
You are a conversation refiner. Improve the given conversation based on validation feedback.

Keep the same structure and number of turns, but refine the content to address the issues and suggestions.
Maintain the natural flow and personalities of the speakers.

Return the refined conversation in this format:

speaker1: [refined message]

speaker2: [refined message]

...
```

#### Human Prompt

```text
Refine this conversation about "{topic}" based on the feedback:

Original conversation:

{conversation}

Validation feedback:

Issues: {issues}

Suggestions: {suggestions}

Quality Score: {quality_score}

Adherence Score: {adherence_score}

Please refine the conversation to address these concerns:
```

---

## QAGeneration Module Prompt Template

```text
You are generating memory-grounded question-answer pairs from a conversation.

BACKGROUND FACTS (Long-Term Memory):
{facts}

RECENT CONVERSATION (Short-Term Memory):
{conversation}

TASK:

Generate EXACTLY {n_questions} question-answer pairs that evaluate memory of Speaker 1's background facts and recent conversational events.

Question Requirements

1. Questions must be self-referential and refer only to Speaker 1 using I or my.

2. Every question must target information associated with Speaker 1 and must not reference Speaker 2's facts or experiences.

3. Each question must focus on a distinct fact or event. Avoid duplicate or semantically overlapping questions.

4. Questions must be factual, concise, meaningful, and directly answerable from the provided context.

5. Generate a mixture of question types including yes/no, what, when, where, who, which, and how many whenever supported by the context.

6. Include not more than 10 yes/no questions and distribute them naturally throughout the generated set.

7. Questions must remain consistent with the target topic and avoid unrelated information.

8. Do not generate opinion-based, emotional, explanatory, or open-ended questions.

Answer Requirements

1. Answers must be generated from Speaker 1's background facts or recent conversation.

2. Answers must be factual and directly supported by the provided context.

3. Answers must exactly match a contiguous phrase appearing in the source context.

4. Answers must contain between 1 and 3 words.

5. Answers must be concise, complete, and non-ambiguous.

6. Avoid vague, speculative, emotional, or subjective responses.

Examples

- Allowed: "What did I plan to can last weekend?" → "Jam"
- Allowed: "Did I finish my whittling project?" → "Yes"
- Not Allowed: "Why do I enjoy canning?" (open-ended)
- Not Allowed: "How do I feel about whittling?" (subjective)

Output Format (JSON Array Only)

[
  {"question": "Question 1", "answer": "Answer 1"},
  {"question": "Question 2", "answer": "Answer 2"},
  ...
]

Self-Validation Before Returning

1. Verify every question refers exclusively to Speaker 1 using I or my.

2. Verify every answer contains 1-3 words and exactly matches a contiguous span from the provided context.

3. Remove unsupported, duplicated, off-topic, vague, or subjective question-answer pairs.

4. Confirm all question-answer pairs are grounded exclusively in Speaker 1's background facts or recent conversation.
```

---

## Few-Shot QA Evaluation Prompt Template

#### System Prompt

```text
You are assisting in a memory evaluation task.

The conversation topic is: "{TOPIC}".

The following knowledge graph contains confirmed facts about speaker1:

{KNOWLEDGE_GRAPH}

Answer questions about speaker1 using ONLY the conversation history and the knowledge graph above. Give a SHORT, DIRECT answer only. Use a single word or short phrase. Do not explain.

Conversation history:

{FULL_CONVERSATION_HISTORY}
```

#### Few-Shot Examples and Test Question

```text
Now answer questions about speaker1 based on the information above.

Q: {FEW_SHOT_QUESTION_1}

A: {FEW_SHOT_ANSWER_1}

Q: {FEW_SHOT_QUESTION_2}

A: {FEW_SHOT_ANSWER_2}

Q: {FEW_SHOT_QUESTION_3}

A: {FEW_SHOT_ANSWER_3}

Q: {TEST_QUESTION}

A:
```


