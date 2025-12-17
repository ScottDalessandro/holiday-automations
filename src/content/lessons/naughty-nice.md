---
title: "Naughty or Nice Calculator"
description: 'Build a holiday quiz that scores kids'' answers to determine if they''re on Santa''s <span class="text-slate-200 font-medium">Nice List</span>, then uses AI to generate a personalized certificate message.'
icon: "🎅"
tutorialNumber: 3
difficulty: "beginner"
order: 3
videoUrl: "https://youtu.be/3h5z36IgEvM"
workflowFile: "workflows/naughty-nice.json"
demoUrl: "https://webinarleadlab.app.n8n.cloud/form/cb886bb5-9879-467f-b034-bc7ff6c05467"
skills:
  - "AI/LLM Integration"
  - "Form Handling"
  - "JSON Parsing"
  - "Prompt Engineering"
  - "Dynamic Content"
shareWith: "Kids, parents, teachers, family members"
businessSkill: "AI integration, form handling, prompt engineering"

workflowDescription: "This workflow uses n8n's Form Trigger to collect quiz responses, sends them to Claude AI for scoring and personalized message generation, parses the JSON response, then displays results on a completion screen."

workflowNodes:
  - icon: "lucide:file-input"
    label: "Form"
    color: "emerald"
  - icon: "simple-icons:anthropic"
    label: "Anthropic"
    color: "amber"
  - icon: "lucide:code"
    label: "Code"
    color: "slate"
  - icon: "lucide:file-output"
    label: "Results"
    color: "rose"

steps:
  - title: "Create the Form Trigger"
    content: 'Add a <strong>Form Trigger</strong> node. Set the title to "Naughty or Nice Calculator" and add 9 form fields: Name (text), Age (number), Email, and 6 multiple-choice questions about sharing, helping, and kindness. Set <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">Respond When</code> to <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">Workflow Finishes</code> — this is critical!'
  - title: "Add the Anthropic Node"
    content: 'Connect an <strong>Anthropic</strong> node. Use <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">claude-3-haiku</code> for speed. The prompt includes scoring rules (A=2pts, B=1pt, C=0pts), category thresholds, and instructions to return JSON with name, score, category, and a personalized message.'
  - title: "Add the Code Node"
    content: 'Add a <strong>Code</strong> node to parse the AI response. The AI returns JSON as text — <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">JSON.parse()</code> converts it to a real object so we can access <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">$json.name</code>, <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">$json.score</code>, etc.'
  - title: "Add the Form Completion Node"
    content: 'Add an <strong>n8n Form</strong> node set to "Completion Screen". Display the results using expressions: <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">{{ $json.name }}</code>, <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">{{ $json.category }}</code>, <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">{{ $json.score }}</code>, and <code class="bg-slate-800 text-amber-300 px-1.5 py-0.5 rounded font-mono text-xs">{{ $json.message }}</code>.'
  - title: "Test Your Workflow"
    content: 'Click the <strong>Test URL</strong> in your Form Trigger, fill out the quiz, and submit. Watch the workflow execute and see your personalized certificate appear!'

codeBlocks:
  - label: "Parse AI Response (Code Node)"
    code: "return JSON.parse($input.first().json.content[0].text);"
  - label: "AI Prompt (Anthropic Node)"
    code: |
      You are Santa's helper reviewing a child's "Naughty or Nice" quiz.

      Here are their answers:

      Name: {{ $json['Q1: What is your First Name?'] }}
      Age: {{ $json['Q2: How old are you?'] }}

      Q4 - Dropped snack: {{ $json['Q4: You see someone drop their snack on the floor. What do you do?'] }}
      Q5 - Clean up toys: {{ $json['Q5: It's time to clean up toys. What's your move?'] }}
      Q6 - Sharing: {{ $json['Q6: Someone wants a turn with something you're using. What do you do?'] }}
      Q7 - Bump into someone: {{ $json['Q7: You accidentally bump into someone. What happens next?'] }}
      Q8 - Chore: {{ $json['Q8: You're asked to help with a small chore. What do you do?'] }}
      Q9 - Someone alone: {{ $json['Q9: You see someone sitting alone. What do you do?'] }}

      Scoring rules:
      - Answers starting with "A" = 2 points (nicest)
      - Answers starting with "B" = 1 point (okay)
      - Answers starting with "C" = 0 points (naughty)

      Calculate their total score out of 12, then determine their category:
      - 10-12: "Officially on the Nice List 🌟"
      - 6-9: "Nice List (with a few warnings) ✅"
      - 3-5: "On the Fence 🤔"
      - 0-2: "Coal is looking likely 😅"

      Double-check your math before responding.

      Respond with ONLY valid JSON in this exact format, no markdown:
      {
        "name": "their name",
        "score": number,
        "maxScore": 12,
        "category": "their category with emoji",
        "message": "A fun, encouraging 2-3 sentence personalized message for the child. Keep it warm and playful, even for low scores. Mention something specific Santa's elves noticed about their answers."
      }
  - label: "Form Completion HTML"
    code: |
      <!DOCTYPE html>
      <html>
      <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Your Nice List Certificate!</title>
        <style>
          * { margin: 0; padding: 0; box-sizing: border-box; }
          body {
            font-family: Arial, sans-serif;
            background: linear-gradient(180deg, #0c1445 0%, #1a237e 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
          }
          .certificate {
            background: linear-gradient(135deg, #fef9f0 0%, #fff 100%);
            border-radius: 20px;
            padding: 40px;
            max-width: 500px;
            text-align: center;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3), 0 0 0 4px #c41e3a, 0 0 0 8px #165b33;
          }
          .emoji { font-size: 60px; margin-bottom: 10px; }
          h1 { font-size: 24px; color: #165b33; margin-bottom: 10px; }
          .name { font-size: 36px; color: #c41e3a; margin: 15px 0; }
          .category { font-size: 22px; font-weight: bold; color: #165b33; margin: 15px 0; }
          .score { background: #165b33; color: white; padding: 10px 25px; border-radius: 20px; display: inline-block; margin: 15px 0; font-size: 18px; }
          .message { font-size: 16px; line-height: 1.6; color: #333; padding: 20px; background: #f8f8f8; border-radius: 12px; border-left: 4px solid #c41e3a; margin: 20px 0; text-align: left; }
          .footer { margin-top: 20px; font-size: 14px; color: #666; }
        </style>
      </head>
      <body>
        <div class="certificate">
          <div class="emoji">🎅</div>
          <h1>Official Nice List Certificate</h1>
          <p>This certifies that</p>
          <div class="name">{{ $json.name }}</div>
          <div class="category">{{ $json.category }}</div>
          <div class="score">Score: {{ $json.score }} / {{ $json.maxScore }}</div>
          <div class="message">{{ $json.message }}</div>
          <div class="footer">🎄 Verified by Santa's Workshop 🎄<br>December 2025</div>
        </div>
      </body>
      </html>

concepts:
  - icon: "📝"
    title: "Form Triggers"
    description: "n8n's built-in forms collect user input without needing external tools. Perfect for quizzes, surveys, and intake forms."
  - icon: "🤖"
    title: "AI Integration"
    description: "LLMs like Claude can score responses, make decisions, and generate personalized content — all in one node."
  - icon: "🔄"
    title: "JSON Parsing"
    description: '<code class="bg-slate-800 px-1 rounded">JSON.parse()</code> converts text that looks like JSON into a real object n8n can work with.'
  - icon: "✍️"
    title: "Prompt Engineering"
    description: "Clear instructions + explicit output format = predictable AI responses. Always specify the exact JSON structure you need."
  - icon: "🎯"
    title: "Dynamic Responses"
    description: "Combine form data with AI to create personalized experiences that feel magical to users."

resources:
  - icon: "📝"
    label: "n8n Form Trigger Docs"
    url: "https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/"
  - icon: "🤖"
    label: "Anthropic API Docs"
    url: "https://docs.anthropic.com/"
  - icon: "📖"
    label: "JSON.parse() - MDN"
    url: "https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse"

bonusIdeas:
  - title: "Lead Qualification Quiz"
    description: "Ask about budget, timeline, and needs. Score responses to categorize leads as Hot, Warm, or Cold."
  - title: "Product Recommendation Quiz"
    description: "Ask about preferences, then use AI to recommend the best fit from your catalog."
  - title: "Personality Quiz for Marketing"
    description: '"What type of X are you?" — Fun, shareable quizzes that segment your audience.'
  - title: "Customer Intake Form"
    description: "Collect info from new clients, then use AI to generate personalized welcome messages."

prevLesson:
  title: "Holiday Joke & Fact Convo Starter"
  slug: "joke-bot"
---
