<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Transcribe Audio Files with AI

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-ai-transcribe)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-transcribe_o2p3q4r1)

---

## Introducing Today's Project!

In this project, I will demonstrate my ability to use Amazon Transcribe for converting audio and video files into text, including advanced features like custom vocabularies and filters. I'm doing this project to learn how to leverage AWS AI services for practical applications like generating subtitles and improving transcription accuracy.

### Tools and concepts

Services I used were Amazon S3 for storing audio files and Amazon Transcribe for speech-to-text conversion. Key concepts I learnt include running baseline and enhanced transcription jobs, creating custom vocabularies to improve accuracy for specific terms, and implementing vocabulary filters to remove unwanted words. I also explored advanced features like real-time transcription, subtitling, and speaker partitioning, and understood the importance of resource cleanup to avoid unnecessary costs.

### Project reflection

This project took me approximately a 1 hour. The most challenging part was iteratively refining the custom vocabulary and filters to achieve the desired transcription accuracy, especially understanding that customization doesn't always provide an immediate perfect solution and that further data and model training are often needed. It was most rewarding to successfully implement real-time transcription and observe the immediate impact of the custom vocabulary and filters, as well as exploring advanced features like subtitling and speaker partitioning, which significantly enhance the utility and accessibility of the transcripts.

I chose to do this project today because I wanted to explore the capabilities of Amazon Transcribe, particularly focusing on real-time transcription and enhancing accuracy with custom vocabularies and filters. Something that would make learning with NextWork even better is more advanced Secret Missions that push for deeper technical exploration and integration with other cutting-edge services like RAG.

---

## S3 and Transcribe

To set up for this project, I'm using an S3 bucket to store the video file that Amazon Transcribe will process, because Amazon Transcribe requires a storage location for the audio/video files it transcribes. The file I'm transcribing is 1-min-clip.mp4.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-transcribe_k1l4m7n0)

---

## Run A Transcription Job

The steps to run a transcription job include:
Head to the Amazon Transcribe console.
Select Transcription jobs from the left-hand navigation panel.
Select Create job.
Enter a job name, such as nextwork-project-baseline-transcription.
For Language settings, keep the default of Specific language and English.
For Model type, select General model.
For Input data, browse S3, find your bucket, select 1-min-clip.mp4, and choose it.
For Output data, keep the default option.
Select Next.
Skip the additional settings.
Select Create job.

Overall, this process took me about 1-2 minutes for the transcription job to change from In progress to Completed.

Amazon Transcribe uses model types as a set of instructions that guide how speech is converted to text. These model types represent the machine learning algorithms and data that Amazon Transcribe uses to understand and process human language.
Use cases of model types include:
Using a general model for everyday speech.
Training custom models for conversations with specific jargon and context, such as medical or legal conversations, to improve transcription accuracy.

By choosing the right model type, Amazon Transcribe can personalize its transcription to your needs and improve the accuracy of speech-to-text conversion.

You can customise a transcription further with subtitling, which adds text files that display words spoken in a video, helping people who are deaf, hard of hearing, or speak different languages to understand a video or audio and speaker partitioning, which helps to label different speakers in an audio recording, indicating who said what, which is helpful for understanding conversations with multiple people.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-transcribe_g0h1i2j3)

---

## Baseline Transcript Review

To start using Amazon Transcribe, I first ran a baseline transcription job, which means I performed the initial transcription without applying any custom settings. This is because it provides a starting point to see how the service performs with the raw audio before I introduce any custom settings or optimizations.

While reviewing the baseline transcript, I noticed that repositories was misspelled as repositoriesies, the technical term 403 Forbidden was mis-transcribed as 4 or 3 forbidden, and speech fillers like um were included. These happened because transcription errors can occur due to factors like background noise, unclear speech, or the tricky nature of language itself. Even smart tools like Amazon Transcribe can struggle with accents, slang, or specialized terms not in their standard training, leading to mistakes or missing parts in the transcription.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-transcribe_s3t6u9v2)

---

## Custom Vocabulary

A custom vocabulary is a list of words or phrases that you want Amazon Transcribe to recognize. It helps Amazon Transcribe understand words it might not normally recognize, especially technical terms (like "403 Forbidden") or acronyms (like "Amazon EC2"). This improves transcription accuracy, particularly for audio that uses specialized language.

To create an item in a custom vocabulary, you need to define two values: the Phrase you want Amazon Transcribe to recognize, and how that phrase should appear in the transcription, which is defined in the DisplayAs column.

My custom vocabulary defines specific terms to improve transcription accuracy. It includes:
The word player, which will be displayed as Player to ensure proper capitalization.
The misspelled word repositoriesies, which will be corrected to repositories.
The mis-transcribed technical term four-or-three-forbidden, which will be corrected to 403 Forbidden.

This helps Amazon Transcribe recognize these terms more accurately in future transcriptions.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-transcribe_e3f4g5h6)

---

## Vocabulary Filters

Another feature in Amazon Transcribe is vocabulary filtering, which blocks out unwanted words like filler words or sensitive information to make transcripts cleaner. It differs from custom vocabularies, which help Amazon Transcribe recognize specific words or phrases more accurately.

My vocabulary filter removes filler words such as 'uh', 'um', and 'like'. To set up this filter, I first created a plain text file named filler-words-filter.txt containing these words separated by commas, and then uploaded this file to Amazon Transcribe when creating the vocabulary filter.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-transcribe_u7v8w9x0)

---

## Enhanced Transcription

### I ran a new transcription with my custom vocabulary and filtering settings

The enhanced transcription is better than the baseline because it accurately transcribes specific terms like '403 Forbidden' and 'player' due to the custom vocabulary, and it masks filler words like 'uh' and 'um' using the vocabulary filter. Additionally, it identifies different speakers and generates subtitles, making the transcript more comprehensive and accessible.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-transcribe_k1l2m3n4)

---

## Real Time Transcription

For my project extension, I experimented with real-time transcription, which allowed me to start a real-time transcription stream and speak into my microphone to see Amazon Transcribe generate a transcription instantly. This helped me understand the advanced use cases of real-time transcription.

Even during real-time transcription, I could use features like custom vocabularies and vocabulary filters to improve accuracy and filter unwanted words. Overall, compared to a transcription job, real-time transcription was instant and provided immediate feedback, which is crucial for applications requiring live processing.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-transcribe_a5b6c7d8)

---

---
