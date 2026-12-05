# Hi, I'm Zsofia Raffa

**EMEA Partner Marketing at AVEVA** — I work with system integrators and OEMs across EMEA, a partner network of around 2,000 AVEVA-certified system integrators.

15+ years of B2B marketing across EMEA and 20+ markets — demand generation, partner marketing and go-to-market strategy at **Tesla Energy, Kodak Alaris, ADLINK Technology** (NVIDIA partner ecosystem), **Mindshare/WPP** (Lufthansa) and **IBM**. LinkedIn Featured Creator, published in LinkedIn News.

Under **zSofisticated** I build and share open AI tools for go-to-market teams: practical systems that do real work, not toy demos.

---

## One system, nine tools

Each repo solves one step. Used together, they take a small or medium-sized B2B team from *"who are we, and who should we talk to?"* to *"what did we learn from the call?"*

```mermaid
flowchart TD
    A["Positioning gem<br/>What makes you different"] --> V["Value proposition gem<br/>What each buyer gets, in numbers"]
    B["ICP gem<br/>Who is worth pursuing"] --> V
    V --> C["Budget allocator<br/>Spend split by channel"]
    V --> D["Outreach personalizer<br/>First lines for GO leads"]
    C --> E["Content engine<br/>Scored posts, branded reels"]
    D --> F["AI slop detector<br/>Checks copy before it ships"]
    E --> F
    F --> G["Meeting intelligence<br/>Follow-up, actions, coaching"]
    G -. learnings feed back .-> B

    classDef plan fill:#C8A96E,stroke:#8B6B3A,color:#0D0D0D
    classDef do fill:#0D0D0D,stroke:#C8A96E,color:#C8A96E
    class A,B,V,C plan
    class D,E,F,G do
```

<sub>Gold = plan (strategy) · Black = do (execution)</sub>

| Step | Tool | What it does | Try it |
|---|---|---|---|
| 1. Define the message | [positioning-messaging-gem](https://github.com/zSofisticated/positioning-messaging-gem) | Builds a positioning statement against the buyer's real alternatives, then stress-tests it with five pass/fail checks | Prompt |
| 2. Pick who to target | [icp-ideal-customer-profile-gem](https://github.com/zSofisticated/icp-ideal-customer-profile-gem) | Defines your ideal customer and scores any lead GO / NOT YET / NO-GO | Prompt |
| 3. Say what each buyer gets | [value-proposition-gem](https://github.com/zSofisticated/value-proposition-gem) | Turns positioning into quantified value propositions for every buyer — and for the partners who sell for you | Prompt + Python + [Live demo](https://zsofisticated.github.io/value-proposition-gem/web/) |
| 4. Split the budget | [campaign-budget-allocator](https://github.com/zSofisticated/campaign-budget-allocator) | Splits a small marketing budget across channels by Reach, Depth and Duration | [Live demo](https://zsofisticated.github.io/campaign-budget-allocator/web/) |
| 5. Open the conversation | [cold-outreach-personalizer](https://github.com/zSofisticated/cold-outreach-personalizer) | Writes personalised first lines — only for leads that passed the ICP check | Prompt + Python |
| 6. Score your posts | [linkedin-content-scorer](https://github.com/zSofisticated/linkedin-content-scorer) | Scores a LinkedIn draft out of 60 before you publish, then rewrites the weak parts | [Live demo](https://zsofisticated.github.io/linkedin-content-scorer/web/) |
| 7. Make video at scale | [remotion-video-editor-automation-generator](https://github.com/zSofisticated/remotion-video-editor-automation-generator) | Turns a spreadsheet of quotes into branded vertical videos | Code |
| 8. Final quality check | [ai-slop-detector-gem](https://github.com/zSofisticated/ai-slop-detector-gem) | Flags writing that sounds like AI filler and rewrites it in plain language | Prompt + Claude Skill |
| 9. Learn from every call | [meeting-intelligence-gem](https://github.com/zSofisticated/meeting-intelligence-gem) | Turns a meeting transcript into a summary, follow-up email, next steps and coaching | Prompt |

Most tools are prompts you paste into Claude, ChatGPT or Gemini — no developers needed to get started.

---

## Connect

[zsofisticated.com](https://zsofisticated.com) · [LinkedIn](https://www.linkedin.com/in/zsofia-raffa)

<sub>zSofisticated tools are personal projects, shared under the MIT licence. Views are my own.</sub>
