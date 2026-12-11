# Bengali YouTube Automation Agent

## Bengali

একটি topic থেকে বাংলা documentary-style short video তৈরি করার জন্য দুইটি n8n Workflow যুক্ত করেছি। প্রথম অংশে script, পাঁচটি image, Kling video clips এবং ElevenLabs narration তৈরি হয়। দ্বিতীয় অংশে clips backup ও normalize করে narration-এর সঙ্গে জোড়া লাগানো হয়, duration যাচাই করা হয় এবং YouTube-এ Private হিসেবে upload করে human approval email পাঠানো হয়।

কাজের মধ্যে model selection, বাংলা উচ্চারণ, video resolution mismatch, API request format, missing node reference এবং duration metadata নিয়ে সমস্যা সমাধান করেছি। Kling 4.0 থেকে Flash এবং ElevenLabs v2 থেকে v4-এ পরিবর্তন করেছি। fal-এর পথ সম্পন্ন না হওয়ায় Upload-Post দিয়ে assembly করেছি।

Victory Day-এর নতুন run-এ Private upload, approval email এবং video playback record করেছি। এরপর approval email-এ Decline দিয়ে Part 2 সফলভাবে শেষ করেছি; ভিডিও Private-ই রেখেছি। Public publishing পরীক্ষা করিনি। Final output-এ narration-এর শেষ শব্দ পুরো শোনা যায়নি, এটি বর্তমান সীমাবদ্ধতা।

## English

I built a Bengali YouTube automation agent using two connected n8n workflows. A topic becomes a documentary script, five images, Kling video clips and ElevenLabs narration. The processing workflow backs up and normalizes the clips, combines them with narration, checks duration, uploads the result to YouTube as Private and emails a human reviewer.

The project involved resolving pronunciation issues, mismatched clip dimensions, request-body errors, broken node references and unavailable duration metadata. I changed Kling 4.0 to Flash and ElevenLabs v2 to v4, and completed assembly through Upload-Post when the fal route was unavailable.

The recorded Victory Day run reached Private upload, approval email and playback. I then selected Decline in the approval email; Part 2 completed successfully and the video remained Private. The Approve-to-Public path was not tested. One final narration word is incomplete in the output. The next iteration will measure audio before assembly and preserve the full ending.
