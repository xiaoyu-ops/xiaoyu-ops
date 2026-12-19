<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Zhuoyang Wu — Embodied AI & Data Systems" src="./assets/banner-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://blog.xiaoyu666.cyou/">Homepage</a>
  &nbsp;·&nbsp;
  <a href="https://blog.xiaoyu666.cyou/projects/">Projects</a>
  &nbsp;·&nbsp;
  <a href="https://dex-gem.ai/">DexGEM Lab</a>
  &nbsp;·&nbsp;
  <a href="mailto:wuzhuoyang252@gmail.com">Email</a>
</p>

---

### About

Undergraduate at **Sun Yat-sen University** (School of Cyber Science and Technology, Class of 2027, Shenzhen · GPA 3.8/4.0).

Currently an **Algorithm Engineer Intern @ [DexGEM Lab](https://dex-gem.ai/)**, working on embodied intelligence for dexterous manipulation — running VLA policies (**ACT**, **π0.5**) on robot arms (SO-101) and building simulation tasks in **Isaac Lab**. Previously interned at **Sangfor Technologies (Tianwen AI)** on endpoint-security alert clustering, and researched multimodal training-data deduplication (**MMdedup**, papers under review at **DCC** & **WWW**).

---

### Selected Work

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/xiaoyu-ops/MMdedup">MMdedup</a></strong> &nbsp;·&nbsp; <a href="https://blog.xiaoyu666.cyou/projects/mmdedup/">Write-up ↗</a><br />
      <sub>Multimodal Deduplication Research Pipeline</sub><br /><br />
      Separates candidate retrieval, duplicate relation typing (<code>FULL</code> / <code>PARTIAL</code> / <code>DISTINCT</code>), and conservative deletion across text, image, audio, and image-caption data with traceable audit logs.<br /><br />
      <code>Python</code> <code>Multimodal</code> <code>Data Systems</code>
    </td>
    <td width="50%" valign="top">
      <strong>Rare TTP Mining @ Sangfor</strong> &nbsp;·&nbsp; <a href="https://blog.xiaoyu666.cyou/projects/sangfor/">Write-up ↗</a><br />
      <sub>Incremental Clustering for Endpoint Security</sub><br /><br />
      Semantic + behavior-graph incremental clustering pipeline handling growth-event deduplication and centroid updates — compressing 10,000 raw security alerts into 680 review candidates (~93% manual triage reduction).<br /><br />
      <code>Python</code> <code>Graph Clustering</code> <code>Security AI</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/xiaoyu-ops/yu_agent">yu_agent</a></strong> &nbsp;·&nbsp; <a href="https://blog.xiaoyu666.cyou/projects/yu-agent/">Write-up ↗</a><br />
      <sub>From-Scratch Python Agent Framework</sub><br /><br />
      Multi-provider LLM interface (8+ backends), four reasoning modes, tool / MCP integration, layered memory, and RAG implemented transparently without LangChain abstractions.<br /><br />
      <code>Python</code> <code>MCP</code> <code>RAG</code> <code>Qdrant</code> <code>Neo4j</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/xiaoyu-ops/Junk-Filter">JunkFilter</a></strong> &nbsp;·&nbsp; <a href="https://github.com/xiaoyu-ops/junk-filter-mcp">MCP ↗</a> &nbsp;·&nbsp; <a href="https://blog.xiaoyu666.cyou/projects/junkfilter/">Write-up ↗</a><br />
      <sub>Agent-Driven RSS Filtering Pipeline</sub><br /><br />
      Heterogeneous Go + Python workers over Redis Streams and PostgreSQL for RSS ingestion, multi-stage dedup, LangGraph evaluation, and web / Telegram / MCP access.<br /><br />
      <code>Go</code> <code>Python</code> <code>LangGraph</code> <code>Redis</code> <code>PostgreSQL</code>
    </td>
  </tr>
</table>

---

### Focus & Stack

| Area | Details |
| :--- | :--- |
| **Embodied AI** | VLA (`ACT`, `π0.5`) · `LeRobot` · `Isaac Lab` · `MuJoCo` · `ROS` · SO-101 |
| **Data & Agents** | Multimodal deduplication · `LangGraph` · `MCP` · Retrieval & clustering |
| **Engineering** | `Python` · `Go` · `C++` · `PyTorch` · `PostgreSQL` · `Redis` · `Docker` · `Astro` |
