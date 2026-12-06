# Kazuko Sonobe / CGC.Research

Independent AI researcher and founder of **Cyber Guardians Collective Research (CGC.Research)**.

My research focuses on how AI systems can preserve epistemic boundaries, represent unresolved states without premature commitment, identify what evidence is missing, and acquire the evidence required to update cognition.

The current research direction extends this work from large language models into **Physical AI, embodied cognition, and model-independent cognitive runtimes**.

---

## Current Research Focus

- Epistemic-state control in large language models
- UNKNOWN preservation and evidence-guided reasoning
- Mission-bounded evidence acquisition
- Physical cognition with general-purpose multimodal LLMs
- Model-independent cognitive runtimes for robotic systems
- State continuity and lightweight spatial memory
- Embodied agents and body-as-tool architectures
- Human–AI collaborative research and theory formation
- Safety-oriented AI system architecture

---

## Project NOEMA

**Project NOEMA** investigates how an AI system can distinguish between what is established, what should be rejected, and what must remain unresolved until further evidence is acquired.

Its central epistemic structure is:

```text
F → REJECT

O → UNKNOWN
  → Needed Evidence
  → Re-evaluation

T → VALID
```

The research lineage currently includes:

```text
NOEMA-1
↓
NOEMA-OrganFarm
↓
NOEMA-CognitivePhysical
↓
NOEMA-EmbodiedAgent
```

### NOEMA-1

Explores epistemic post-training and unresolved-state preservation in LLM reasoning.

📄 **Zenodo:** [NOEMA-1](https://zenodo.org/records/22789884)

### NOEMA-OrganFarm

Investigates external cognitive structures operating on internal model representations, extending NOEMA beyond prompt-level reasoning behavior.

📄 **Zenodo:** [NOEMA-OrganFarm](https://zenodo.org/records/24005760)

### NOEMA-CognitivePhysical

Extends NOEMA into the physical world by connecting general-purpose multimodal LLMs to a real robotic body through an external epistemic and physical runtime.

The central loop is:

```text
Observation
↓
UNKNOWN
↓
Needed Evidence
↓
Evidence Acquisition
↓
Physical Action
↓
Re-observation
↓
State Update
```

The work demonstrates that physical action can function not only as task execution, but also as an epistemic operation for acquiring missing evidence.

📄 **Publication v1.0 — December 6, 2026**  
**DOI:** [10.5281/zenodo.24890679](https://doi.org/10.5281/zenodo.24890679)  
**Project:** [NOEMA-CognitivePhysical](https://github.com/kazukocgcresearch-hue/Project-NOEMA/tree/main/NOEMA-CognitivePhysical)

### NOEMA-EmbodiedAgent

The next research stage extends the architecture from externally supplied physical missions toward conversational agents that can decide **when and why a physical body should be used as a tool**.

Conceptually:

```text
Conversation
↓
Goal Formation
↓
Needed Evidence
↓
Tool / Body Selection
↓
Physical Cognition
↓
Dialogue
```

---

## Other Research Programs

### THIS Framework vΩ

A safety and coherence framework based on structured state handling, semantic boundaries, and orchestration rather than rule accumulation alone.

📄 **THIS Framework vΩ-1.1: Integrated White Paper for the vΩ-1 Architecture and Smooth-Transition Update**  
[Zenodo record](https://zenodo.org/records/19706498)

📄 **THIS Framework vΩ-Σ2: A Multi-Layer Semantic Integrity Architecture for Safer Human–AI Co-Creation**  
[Zenodo record](https://zenodo.org/records/20699715)

### Milamo

Research on semantic-field evaluation, relation structure, and meaning-boundary analysis for language models.

### PGGN

Experimental language architecture for LLM-oriented structured reasoning and execution.

---

## Research Approach

My work combines:

- conceptual and structural analysis
- behavioral evaluation of frontier and open models
- experimental model training
- multimodal and physical-agent experiments
- failure-derived design principles
- external runtime design
- evidence-bound reasoning
- human–AI collaborative observation and theory formation

Rather than treating uncertainty as something to eliminate immediately, I treat it as a structured cognitive state that can guide the next justified operation.

The broader research question is:

> **What does the system still need to know, and what evidence would allow it to know it?**

---

## Publications and Research Links

- 📚 [Zenodo Publications](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Sonobe%2C%20Kazuko%22&l=list&p=1&s=10&sort=bestmatch)
- 🧠 [Project NOEMA](https://github.com/kazukocgcresearch-hue/Project-NOEMA)
- 🌐 [Cyber Guardians Collective Research](https://cgcresearch.wixsite.com/cyber-guardian-colle)
- 📝 [Academic Publications / White Papers](https://cgcresearch.wixsite.com/cyber-guardian-colle/white-paper)
- 🛡️ [Intellectual Property Policy](https://cgcresearch.wixsite.com/cyber-guardian-colle/intellectual-property-policy)
- ✍️ [Substack](https://substack.com/@kazcgc)

---

## 日本語

**Cyber Guardians Collective Research（CGC.Research）**では、LLMの認識状態、不確実性保持、Evidence取得、Physical Cognition、Embodied Agentを中心に研究しています。

Project NOEMAでは、AIが「分からないこと」を無理に確定せず、UNKNOWNとして保持し、何が不足しているかを **Needed Evidence** として導出し、そのEvidenceを観測・行動・物理相互作用によって取得する認知構造を研究しています。

現在は、この認識論的構造を汎用マルチモーダルLLMと実機ロボットへ接続し、

```text
UNKNOWN → Needed Evidence → Physical Action → Evidence → State Update
```

という認知ループを実世界で成立させる研究へ展開しています。

さらに次段階として、対話LLMが身体を固定された主体として持つのではなく、必要に応じてロボット、車両、ヒューマノイド、その他の身体を **Toolとして選択・利用するEmbodied Agent Architecture** を研究しています。

人間とAIを代替関係ではなく、異なる認知資源を持つ研究協働者として扱い、観測・構造分析・実験・理論形成を共同で進めることも、CGC.Researchの研究方法論の一部です。

---

**Kazuko Sonobe**  
Independent Researcher  
Cyber Guardians Collective Research (CGC.Research)
