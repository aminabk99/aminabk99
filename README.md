**Hello! I'm Amina — welcome to my GitHub profile!**

I'm a Computer & Information Science student at the University of Michigan–Dearborn, specializing in AI pipelines, agentic systems, and the Azure/Microsoft ecosystem. I build end-to-end AI products — from local LLM agents and RAG pipelines to Azure AD automation and Power Apps — and I care about clean architecture, clear documentation, and projects that actually run.

🌐 **[Portfolio Website](https://aminabk99.github.io)**

---

### 📌 Featured Projects

<table>
  <tr>
    <td width="50%">
      <b><a href="https://github.com/aminabk99/SentinelCodeAI">SentinelCodeAI</a></b> · v1 released<br/>
      <sub>
        Reviews GitHub pull requests with an open model that runs inside your own GitHub Actions job. One file to install, no server, no API key. In testing it described 20 of 24 planted bugs and 21 of 34 real ones from open-source projects. It tends to miss bugs that need reasoning about logic, and it flagged 10 of 58 correct changes as high severity, so by default only critical findings, or an incomplete review, fail the check. <a href="https://github.com/aminabk99/SentinelCodeAI/pull/2">See a review</a>.
      </sub><br/><br/>
      <sub><b>Python · GitHub Actions · Ollama · qwen2.5-coder</b></sub>
    </td>
    <td width="50%">
      <b>AzureAutoFix</b><br/>
      <sub>
        Azure AD sign-in error helper. Looks up AADSTS error codes, searches a 350-code catalog when a code is outside the curated set, and says so when it isn't sure. Then it shows the steps, calls the MS Graph API for the fixes it can make, or drafts an escalation email.
      </sub><br/><br/>
      <sub><b>Python · PyTorch · FastAPI · MS Graph API · Docker · Azure AD</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <b>M365Mind</b><br/>
      <sub>
        Local search over Microsoft 365 governance policies. Ask a question and get the matching policies back with citations. Combines vector and keyword search, reranks with a cross-encoder, and offers an optional local-LLM summary. No policy content leaves your machine.
      </sub><br/><br/>
      <sub><b>Python · FastAPI · LlamaIndex · ChromaDB · Ollama · Docker</b></sub>
    </td>
    <td width="50%">
      <b>Local LLM Coding Agent</b><br/>
      <sub>
        A local AI coding agent that writes and reads files and runs commands via a structured JSON action loop (up to 20 steps). Handles malformed LLM output via a JSON recovery fallback. Exposed through a FastAPI /chat endpoint with session memory and a dark-themed web UI.
      </sub><br/><br/>
      <sub><b>Python · FastAPI · Ollama · Agentic AI</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <b>Expense Tracker</b><br/>
      <sub>
        A past project, no longer running: a canvas app built on Microsoft Power Apps with a Dataverse backend. Integrates Office 365 user identity for per-user data filtering, live spend dashboards, and monthly trend charts. Features a global theming system (Default, Dark, High Contrast) driven by a single URL parameter.
      </sub><br/><br/>
      <sub><b>Power Apps · Dataverse · PowerFx · Office 365</b></sub>
    </td>
    <td width="50%">
      <b>AI Credential Detector</b><br/>
      <sub>
        Detects credential stuffing in simulated login traffic using per-IP attempt counts, failure rates, and bursts. Compares three ML models and a rule baseline, and shows why the threshold matters more than the model. Includes a Streamlit UI.
      </sub><br/><br/>
      <sub><b>Python · Machine Learning · Streamlit · Security Analytics</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <b>Gallery-Sorter</b><br/>
      <sub>
        A TikTok-style Android gallery cleaner. Loads all photos and videos into a full-screen vertical swipe feed — swipe left to delete. Handles Android 11+ system permission dialogs, video autoplay, and deleted item history. Built with MVVM, Coroutines, and Jetpack Navigation.
      </sub><br/><br/>
      <sub><b>Kotlin · Android · MVVM · MediaStore API · Jetpack</b></sub>
    </td>
    <td width="50%">
      <b>Digital 4-Bit CPU</b><br/>
      <sub>
        A fully functional 4-bit R-Type CPU built from logic gates in a digital circuit simulator. Implements the complete datapath: program counter, instruction registers, register file, ALU, and control logic across fetch, decode, execute, and write-back stages.
      </sub><br/><br/>
      <sub><b>Digital Logic · CPU Design · Computer Organization</b></sub>
    </td>
  </tr>
</table>

---

### 🛠 Technical Skills

<table>
  <tr>
    <td width="25%"><b>Languages</b><br/><sub>Python · Java · Kotlin · C++ · JavaScript · SQL</sub></td>
    <td width="25%"><b>AI / ML</b><br/><sub>LLM agents · RAG · Ollama · PyTorch · LlamaIndex · ChromaDB · Hugging Face · Scikit-learn</sub></td>
    <td width="25%"><b>Cloud & Platform</b><br/><sub>Azure AD · MS Graph API · Power Apps · Power BI · Docker · Railway · SharePoint</sub></td>
    <td width="25%"><b>Backend & Mobile</b><br/><sub>FastAPI · REST APIs · GitHub App API · Android (MVVM · Jetpack) · Dataverse · PowerFx</sub></td>
  </tr>
</table>

---

<sub>Explore the pinned repositories below for implementations and documentation.</sub>
