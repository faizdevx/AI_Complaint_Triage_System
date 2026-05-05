# AI_Complaint_Triage_System
A business automation workflow that analyzes small businesses overwhelmed by WhatsApp messages, emails, and Instagram DMs to help them handle communications efficiently.


# Problem

Small businesses receive customer complaints from:

->WhatsApp
->Email
->Instagram DMs

Issues:

->No centralized system
->No prioritization
->Slow or missed responses
->Owner manually firefighting like it’s 2009

# Solution = TRIAGE ENGINE

->Collects complaints from all platforms
->Normalizes them into one pipeline
->Uses AI to:
  1)classify
  2)detect urgency
  3)summarize
->Routes to the right action instantly

# system architecture

'''
[ WhatsApp ]   [ Email ]   [ Instagram ]
        ↓          ↓            ↓
        →→→  n8n Ingestion Layer  ←←←
                    ↓
             Preprocessing Layer
                    ↓
                AI Engine
                    ↓
        Classification + Priority
                    ↓
     Routing Engine (Rules + AI)
                    ↓
  Notifications + Storage + Dashboard

'''

# channel integration 

1)whatsapp
->whatsapp business api 
2)email
3)instagram
->meta graph api 

# ai layer

'''
You are an AI complaint triage system.

Analyze the complaint and return:
- category (billing, product, delivery, abuse, general)
- urgency (low, medium, high, critical)
- sentiment (positive, neutral, negative)
- summary (1 sentence)

Return JSON only

'''

# decision engine 

| Condition           | Action            |
| ------------------- | ----------------- |
| critical + negative | instant alert     |
| delivery issue      | send to logistics |
| billing issue       | send to finance   |
| abuse               | escalate          |


# auto response 

send via whatsapp/email automatically 

# storage 

mongodb used for tracking complaint volume,repsonse time,category distribution,unresolved cases


# file structure 

ai-complaint-triage-smb/
│
├── n8n/
│   └── workflow.json
│
├── prompts/
│   └── triage.txt
│
├── integrations/
│   ├── whatsapp.md
│   ├── gmail.md
│   └── instagram.md
│
├── dashboard/ (optional)
│
├── demo/
│   └── demo.gif
│
└── README.md


  
