---
title: "ใช้ Claude Code ใน Docker Sandbox ด้วย Azure Foundry โดยไม่เก็บ Credential ไว้ใน Sandbox"
description: "รัน Claude Code ใน Docker Sandbox (sbx) อย่างปลอดภัย โดยใช้ Claude Model ที่ Deploy เองบน Azure Foundry และ ใช้ Entra ID Token จากเครื่อง Host (ไม่เก็บไว้ใน Sandbox) ผ่าน sbx secret set-custom"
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

เราจะให้ Entra ID Token ถูกสร้างที่เครื่อง Host ของเรา แล้วใส่ Secret Placeholder ให้ Claude Code ใน Docker Sandbox ถือแทน ตอน Claude Code ส่ง Request ออกไปหา Azure Foundry จะมี Proxy ที่รันอยู่ฝั่ง Host คอยสลับ Placeholder เป็น Token จริงให้ ทำให้ Claude Code ที่รันอยู่ใน Sandbox ไม่เคยเห็น Credential ของเราเลย ปลอดภัยสุด ๆ

<svg viewBox="0 0 1000 345" role="img" aria-labelledby="inject-title inject-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;font-family:inherit">
  <title id="inject-title">แนวคิดการสลับ Secret Placeholder เป็น Entra ID Token จริงที่เครื่อง Host</title>
  <desc id="inject-desc">Claude Code ใน Docker Sandbox ส่ง Request พร้อม Secret Placeholder ออกมา Proxy ที่อยู่บนเครื่อง Host รันคำสั่ง az account get-access-token เพื่อได้ Token จริง แล้วสลับ Placeholder เป็น Token จริงก่อนส่งต่อไปที่ Azure Foundry Token จริงไม่เคยเข้าไปใน Sandbox</desc>
  <defs>
    <marker id="inject-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0 0L10 5L0 10z" fill="currentColor"/>
    </marker>
  </defs>
  <g fill="none" stroke-width="2">
    <g stroke="currentColor" opacity="0.5" stroke-dasharray="6 4">
      <rect x="10" y="40" width="300" height="140" rx="12"/>
      <rect x="350" y="40" width="300" height="250" rx="12"/>
      <rect x="690" y="40" width="300" height="140" rx="12"/>
    </g>
    <rect x="40" y="85" width="240" height="64" rx="8" stroke="#16a34a"/>
    <g stroke="#2563eb">
      <rect x="380" y="85" width="240" height="64" rx="8"/>
      <rect x="380" y="195" width="240" height="64" rx="8"/>
    </g>
    <rect x="720" y="85" width="240" height="64" rx="8" stroke="#9333ea"/>
    <g stroke="currentColor" color="#9ca3af" marker-end="url(#inject-arrow)">
      <path d="M280 117H378"/>
      <path d="M620 117H718"/>
      <path d="M500 149V193"/>
    </g>
  </g>
  <g fill="currentColor" font-size="15" text-anchor="middle">
    <g font-weight="700" font-size="17">
      <text x="160" y="28">Docker Sandbox</text>
      <text x="500" y="28">Host (เครื่องเรา)</text>
      <text x="840" y="28">Azure</text>
    </g>
    <text x="160" y="112">Claude Code</text>
    <text x="500" y="112">sbx proxy</text>
    <text x="500" y="222">az account get-access-token</text>
    <text x="840" y="112">Azure Foundry</text>
    <g font-size="13" opacity="0.7">
      <text x="160" y="132">ถือแค่ &lt;sbx-cs-xxxxxxxx&gt;</text>
      <text x="500" y="132">สลับ Placeholder เป็น Token จริง</text>
      <text x="500" y="242">ได้ Token จริง (cache ไว้ 1h)</text>
      <text x="840" y="132">ตรวจสอบ Token และ Role</text>
      <text x="329" y="105">Placeholder</text>
      <text x="669" y="105">Token จริง</text>
      <text x="580" y="176" text-anchor="start">รันคำสั่งบน Host</text>
    </g>
    <text x="500" y="325" font-size="14" opacity="0.7">Token จริงอยู่ที่ฝั่ง Host เท่านั้น ไม่เคยเข้าไปใน Sandbox</text>
  </g>
</svg>

## ให้สิทธิ์ใช้งาน Azure Foundry

ทีนี้เริ่มจากให้สิทธิ์ตัวเราใน Azure ให้ใช้งาน Azure Foundry ได้ก่อน โดยใช้ Role เป็น `Foundry User` หรือ `Cognitive Services User` อย่างใดอย่างหนึ่ง

ผมขอใช้ `Cognitive Services User` ละกัน

![Assign Role Cognitive Services User ให้ User](/blog/claude-code-docker-sandbox-azure-foundry/4.png)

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

![Claude Code Connect กับ Azure Foundry ได้แล้ว](/blog/claude-code-docker-sandbox-azure-foundry/5.png)

## สรุปว่าเราทำอะไรไปบ้าง

มาสรุปกันหน่อยเนอะว่าที่ทำมาทั้งหมดมันทำงานยังไง

`.claude/settings.json` ที่เราตั้งไว้ คือการบอก Claude Code ให้ Connect กับ Azure Foundry โดยใช้ Entra ID Token แต่เราไม่ได้ใส่ Token จริงลงไป เพราะมันคือ Credential ของเรา ถ้า AI Agent รู้ก็ไม่ปลอดภัย

เราเลยใช้ระบบจัดการ Secret ที่ Docker Sandbox เตรียมไว้ให้ (`sbx secret set-custom`) โดยค่า Secret จริง ๆ มาจากคำสั่ง

```bash
az account get-access-token --resource https://cognitiveservices.azure.com --query accessToken --out tsv
```

ซึ่ง Access Token ของเรามีอายุประมาณ 75 นาที ผมเลยตั้ง `--refresh "1h"` ให้ Token ที่ได้จากคำสั่งถูก Cache ไว้ 1 ชั่วโมง พอครบแล้วก็จะรันคำสั่งขอ Token ใหม่ให้เอง (ถ้าไม่ตั้ง มันจะรันคำสั่งทุกครั้งที่ต้องใช้)

Token จริงจะถูกสร้างและเก็บไว้ที่เครื่อง Host ของเราเท่านั้น Sandbox ถือแค่ Secret Placeholder `<sbx-cs-xxxxxxxx>` พอ Request วิ่งผ่าน Proxy ที่อยู่ฝั่ง Host มันก็จะสลับ Placeholder เป็น Token จริงให้เฉพาะ Request ที่ไปหา Host ที่เรา Allow ไว้ นั่นเอง

ส่วนเรื่อง Allow Network ก็ไม่มีอะไรมาก แค่ Docker Sandbox Block Network ส่วนใหญ่ไว้เป็น Default อยู่แล้ว เราก็แค่ Allow เฉพาะ Azure Foundry ของเราเท่านั้น

เพียงเท่านี้ เราก็ใช้ Claude Code ใน Docker Sandbox ผ่าน Azure Foundry ได้แล้ว โดยไม่ต้องเอา Credential ของเราเข้าไปใน Sandbox เลย

ขอบคุณที่อ่านมาถึงตรงนี้นะครับ หวังว่า Blog นี้จะเป็นประโยชน์กับทุกคนที่อยากใช้ Claude Code ใน Docker Sandbox กับ Azure Foundry โดยไม่ต้องกังวลเรื่อง Credential ของตัวเอง

ขอบคุณครับ

## อ้างอิง

- [Claude Code on Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry)
- [Docker Sandboxes: Credential injection](https://docs.docker.com/sandboxes/credentials/injection/)
- [Docker Sandboxes: Custom secrets](https://docs.docker.com/sandboxes-cli/configuration/credentials/custom-secrets/)
