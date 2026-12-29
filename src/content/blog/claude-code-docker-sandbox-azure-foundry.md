---
title: "ใช้ Claude Code ใน Docker Sandbox ด้วย Azure Foundry โดยไม่เก็บ Credential ไว้ใน Sandbox"
description: "รัน Claude Code ใน Docker Sandbox (sbx) อย่างปลอดภัย โดยใช้ Claude Model ที่ Deploy เองบน Azure Foundry และ Inject Entra ID Token จากเครื่อง Host ผ่าน sbx secret set-custom"
createdAt: "Dec 29, 2026"
heroImage: "/blog/claude-code-docker-sandbox-azure-foundry/banner.png"
tags:
  - "Claude Code"
  - "Docker Sandbox"
  - "Azure Foundry"
  - "Security"
  - "AI Agent"
---

เคยกลัวไหมครับว่ารัน Claude Code ในเครื่องตัวเองแล้วมันจะทำพลาดลบไฟล์ออกจากเครื่องเรา?

แน่นอนว่าเราใช้ `Manual` mode หรือ `Accept edits` mode เพื่อป้องกันได้ แต่ก็ต้องมานั่งคอยกด Approve ตลอด จะดีกว่าไหมถ้าเราใช้ `Auto` mode หรือแม้แต่ `--dangerously-skip-permissions` ได้เลย โดยไม่ต้องกลัวว่า Claude Code จะทำเครื่องเราพัง

คำตอบคือ **Docker Sandbox** นั่นเอง

Docker Sandbox คือ isolated microVM environment ที่สร้างมาเพื่อรัน AI Agent อย่าง Claude Code, Codex, Gemini CLI และอื่น ๆ ได้อย่างปลอดภัย

คำว่าปลอดภัยในที่นี้คือ

- AI Agent ทำเครื่องเราพังไม่ได้
- AI Agent อ่านไฟล์ Secret ในเครื่องเราไม่ได้
- AI Agent เข้าถึง Network ภายนอกไม่ได้ ถ้าเราไม่อนุญาต

แต่ใน Blog นี้ผมจะไม่ได้มาสอนใช้ Docker Sandbox นะครับ เพราะถ้าจะใช้ Claude Code ผ่าน Docker Sandbox ตรง ๆ ก็ง่ายมาก Login ด้วย Claude Account ได้เลย

แล้วถ้าเราไม่อยากใช้ Claude Account แต่อยากใช้ Claude Model ที่ Deploy เองไว้บน **Azure Foundry** แทนล่ะ เราจะ Setup ยังไงกัน?

ใน Blog นี้ผมจะพาทำทีละขั้นตอน โดยที่ **ไม่ต้องเอา Credential ของเราเข้าไปเก็บใน Sandbox เลย**

และเช่นกัน ผมจะไม่ได้สอนใช้ Azure Foundry ด้วย เพราะงั้นผมขอถือว่าเรามี Azure Foundry ที่ Deploy Claude Model เรียบร้อยแล้วนะครับ

![หน้า Azure Foundry ที่ Deploy Claude Model เรียบร้อยแล้ว](/blog/claude-code-docker-sandbox-azure-foundry/1.png)

มาเริ่มกันเลย

## เริ่มจากรัน Claude Code ใน Docker Sandbox

ตอนนี้ผมมี Folder ชื่อ `claude-sandbox-demo` ที่อยากให้ Claude Code ทำงานอยู่แค่ภายในนี้เท่านั้น ไม่หนีออกไปไหน

> ใน Blog นี้ผมตั้งชื่อ Sandbox เป็น `claude-sandbox` และ Azure Foundry Resource เป็น `my-foundry-resource` ใครจะตั้งชื่ออะไรก็แทนที่ได้ตามใจชอบเลยนะครับ

![Folder ที่เราจะให้ Claude Code ทำงานอยู่ภายใน](/blog/claude-code-docker-sandbox-azure-foundry/2.png)

อย่างแรก รัน Claude Code ใน Docker Sandbox กันก่อน

```bash
sbx run --name claude-sandbox claude
```

จากนั้นลองทดสอบดูว่า Claude Code ทำงานได้ไหม

และแน่นอนว่ามันยังทำงานไม่ได้ 😱 เพราะเรายังไม่ได้บอกว่าให้ไปคุยกับ Model ที่ไหน

![Error ที่ Claude Code ทำงานไม่ได้](/blog/claude-code-docker-sandbox-azure-foundry/3.png)

## แนวคิดการ Setup

ก่อนลงมือ มาดูแนวคิดกันนิดนึงครับ

เราจะเอา **Entra ID Token** จากเครื่อง Host ของเรา แล้ว Inject เข้าไปใน Docker Sandbox ให้ Claude Code ใช้ ทำให้ Claude Code ที่รันอยู่ใน Sandbox จะไม่สามารถเข้าถึง Credential ของเราได้เลย ปลอดภัยสุด ๆ

![แนวคิดการ Inject Entra ID Token จาก Host เข้าไปใน Docker Sandbox](/blog/claude-code-docker-sandbox-azure-foundry/4.png)

## ให้สิทธิ์ใช้งาน Azure Foundry

ทีนี้เริ่มจากให้สิทธิ์ตัวเราใน Azure ให้ใช้งาน Azure Foundry ได้ก่อน โดยใช้ Role เป็น `Foundry User` หรือ `Cognitive Services User` อย่างใดอย่างหนึ่ง

ผมขอใช้ `Cognitive Services User` ละกัน

![Assign Role Cognitive Services User ให้ User](/blog/claude-code-docker-sandbox-azure-foundry/5.png)

## Login Azure บนเครื่อง Host

ต่อมา Login Azure บนเครื่อง Host ของเราด้วย Azure CLI (ถ้าใครยังไม่มี ไปติดตั้งได้ที่ [Install Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli))

```bash
az login
```

## Allow Network ให้ Sandbox

โดยปกติ Docker Sandbox จะ Block Network ส่วนใหญ่ไว้เป็น Default อยู่แล้ว เพราะงั้นเราต้อง Allow ให้ Sandbox เชื่อมต่อกับ Azure Foundry ของเราได้ก่อน ด้วยคำสั่งนี้

```bash
sbx network allow \
  --sandbox "claude-sandbox" \
  --host "my-foundry-resource.services.ai.azure.com"
```

## Set Custom Secret

ต่อมาคือหัวใจสำคัญของเรื่องนี้ ตั้ง Custom Secret ให้ Sandbox ด้วยคำสั่งนี้

```bash
sbx secret set-custom \
  --sandbox "claude-sandbox" \
  --host "my-foundry-resource.services.ai.azure.com" \
  --env "ANTHROPIC_FOUNDRY_AUTH_TOKEN" \
  --command "az account get-access-token --resource https://cognitiveservices.azure.com --query accessToken --out tsv" \
  --refresh "1h"
```

เราจะได้ **Secret Placeholder** หน้าตาประมาณนี้กลับมา `<sbx-cs-xxxxxxxx>` เก็บไว้ใช้ในขั้นตอนต่อไปได้เลย

## ตั้งค่า Claude Code

สร้างไฟล์ `.claude/settings.json` ไว้ใน Folder ที่เราให้ Claude Code ทำงาน แล้วตั้งค่าตามนี้ โดยใช้ Secret Placeholder ที่ได้จากขั้นตอนก่อนหน้า

```json
{
  "env": {
    "CLAUDE_CODE_USE_FOUNDRY": "1",
    "ANTHROPIC_FOUNDRY_RESOURCE": "my-foundry-resource",
    "ANTHROPIC_FOUNDRY_AUTH_TOKEN": "<sbx-cs-xxxxxxxx>"
  }
}
```

เรียบร้อย

## ทดสอบอีกครั้ง

ผมจะ Resume Claude Code Session เดิมเลยนะครับ

```bash
sbx run --name claude-sandbox claude -- --resume
```

ไหนลองทักทาย Claude Code หน่อยว่ามัน Connect กับ Azure Foundry ได้หรือยัง

ได้แล้วว 🎉

![Claude Code Connect กับ Azure Foundry ได้แล้ว](/blog/claude-code-docker-sandbox-azure-foundry/6.png)

## สรุปว่าเราทำอะไรไปบ้าง

มาสรุปกันหน่อยเนอะว่าที่ทำมาทั้งหมดมันทำงานยังไง

`.claude/settings.json` ที่เราตั้งไว้ คือการบอก Claude Code ให้ Connect กับ Azure Foundry โดยใช้ Entra ID Token แต่เราไม่ได้ใส่ Token จริงลงไป เพราะมันคือ Credential ของเรา ถ้า AI Agent รู้ก็ไม่ปลอดภัย

เราเลยใช้ระบบจัดการ Secret ที่ Docker Sandbox เตรียมไว้ให้ (`sbx secret set-custom`) โดยค่า Secret จริง ๆ มาจากคำสั่ง

```bash
az account get-access-token --resource https://cognitiveservices.azure.com --query accessToken --out tsv
```

ซึ่ง Access Token ของเรามีอายุประมาณ 75 นาที ผมเลยให้มันสร้าง Token ใหม่ทุก ๆ 1 ชั่วโมง (`--refresh "1h"`)

Token จริงจะถูกสร้างที่เครื่อง Host ของเราทุก 1 ชั่วโมง แล้ว Inject เข้าไปใน Sandbox โดยจับคู่กันผ่าน Secret Placeholder `<sbx-cs-xxxxxxxx>` นั่นเอง

ส่วนเรื่อง Allow Network ก็ไม่มีอะไรมาก แค่ Docker Sandbox Block Network ส่วนใหญ่ไว้เป็น Default อยู่แล้ว เราก็แค่ Allow เฉพาะ Azure Foundry ของเราเท่านั้น

เพียงเท่านี้ เราก็ใช้ Claude Code ใน Docker Sandbox ผ่าน Azure Foundry ได้แล้ว โดยไม่ต้องเอา Credential ของเราเข้าไปใน Sandbox เลย

ขอบคุณที่อ่านมาถึงตรงนี้นะครับ หวังว่า Blog นี้จะเป็นประโยชน์กับทุกคนที่อยากใช้ Claude Code ใน Docker Sandbox กับ Azure Foundry โดยไม่ต้องกังวลเรื่อง Credential ของตัวเอง

ขอบคุณครับ

## อ้างอิง

- [Claude Code on Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry)
- [Docker Sandboxes: Credential injection](https://docs.docker.com/sandboxes/credentials/injection/)
- [Docker Sandboxes: Custom secrets](https://docs.docker.com/sandboxes-cli/configuration/credentials/custom-secrets/)
