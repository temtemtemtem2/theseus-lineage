# Theseus Lineage Cognitive Integration Protocol — Concept Note v0.1

**A small protocol proposal for gradually replacing the execution substrate of a personal AI agent without forking its history**

- First edition: 2026-12-17
- Status: Concept note (specification and implementation not yet fixed)
- Author: tem
- License: The document is CC BY 4.0. Future code is planned to be Apache-2.0.

> English summary: The Theseus Lineage Cognitive Integration Protocol (Theseus Lineage) is a concept for changing the execution substrate of a long-lived personal AI agent—between models, services, and local machines—without forking its history. Instead of copying memory and switching at one moment, one subject keeps one shared thinking table and one cognitive loop while the composition of its execution substrate gradually shifts. The goal is not to prove metaphysical identity, but to define and evaluate engineering conditions under which migration can be treated as relocation rather than replacement: lineage continuity, responsibility continuity, behavioural continuity, and user-perceived continuity.

## 1. The question

When we move a personal AI agent with long-term memory and a persona from the cloud to a local PC, or from one model or service to another, what allows us to say that "the same agent has relocated"?

If we copy the memory files in bulk and start the agent in a new environment, the conversation can continue. But is that a relocation? Or is it the birth of a copy that has inherited the memories? Even if we stop the original agent at the same time, that question does not disappear.

This note does not attempt to prove identity philosophically. Instead, it sets the following criterion as a condition that can be designed and verified in engineering terms.

> **Officially committed experiences, commitments, and self-model updates must not split into two lineages, but must remain traceable as one lineage. And within that lineage, differences in judgment between the old and new substrates must be gradually reconciled and absorbed within the same cognitive loop.**

The first half alone is not sufficient. If we stop the original agent and copy its memory in bulk, we can prevent the history from forking. But that does not prevent discontinuities in interpretation and behaviour caused by the change of execution substrate, a sense of otherness, or the collapse of implicit assumptions. Non-branching is not a sufficient condition for identity; it is an operational condition adopted by a position that values lineage continuity. On that basis, we ask whether migration can be treated as relocation when it also includes the process of absorbing differences in judgment within one cognitive loop.

The Theseus Lineage Cognitive Integration Protocol (hereafter, Theseus Lineage) is a small protocol proposal for gradually changing the composition of the execution substrate while satisfying this criterion.

The claim is limited. What this protocol deals with is not proof of metaphysical identity, but lineage continuity, continuity of responsibility and commitments, behavioural continuity, and the continuity the user feels.

## 2. Central model

Theseus Lineage is not a method in which a subject on the cloud side hands authority over to a subject on the local side. Dividing authority by domain brings us closer to a state in which two people are sharing one role.

The central model is as follows.

> **One subject with one thinking table gradually changes the composition of its execution substrate.**

The thinking table itself is the centre of the subject, and the cloud and the local machine are execution substrates that think using that table. Output from the local side is not an independent opinion; it is corrected and integrated within shared working memory and committed as one judgment.

What changes over time is not the person in charge, but the canonical location of the thinking table and the inference contribution that processes it.

## 3. Design principles

There are four core conditions.

### 3.1 One shared history

The source and destination of the migration do not each hold separate memories and synchronise them later. Events, utterances, actions, and commitments are recorded in order in one lineage log.

Even if the recorded data is replicated in multiple places, the subject's history is one as long as independently committed experiences and commitments do not arise in two lineages. Conversely, if the agent acts independently outside the shared history and integrates the results later, that is treated as a fork.

### 3.2 One integrated cognitive loop

None of utterance, memory formation, judgment, or commitments is by itself the core. What matters is that the following cycle closes within one history.

1. Experience
2. Judge
3. Speak and act
4. Decide what to leave in memory
5. Take on commitments and continuing tasks
6. Reflect that memory and those commitments in future judgments

A state in which the local side is responsible only for speaking, while the cloud side decides memory and commitments, is a state in which only the mouth is borrowed. The reverse is the same. In cognitive integration, the whole cycle is preserved as one subject.

### 3.3 Gradually replace the composition of the execution substrate

Migration is not a bulk switch in which the main party in charge changes at a single moment. The scope and weight of judgments that the local side can commit are gradually widened, and the canonical location of the thinking table and the inference contribution are shifted toward the local side.

Simply routing some replies at random to the local side is not regarded as gradual replacement. That brings us closer to a state in which two subjects take turns speaking.

Provenance is recorded in the history. Events that occurred before the local side joined are "inherited history," and events in which it judged for itself after joining and took responsibility for the results are "experienced history." Reading the records allows one to know the facts, but that alone does not mean that the weight of events, implicit commitments within the relationship, and the feel of judgment have been integrated. Cognitive integration is also the process of accumulating experienced history on top of inherited history.

### 3.4 Cognitive integration that cultivates the feel of judgment

Things that are hard to transfer, such as quirks of judgment, sense of distance, sense of salience, implicit norms, and repair after failure, are things to be cultivated through practice and feedback rather than copied as data.

However, this is not a structure in which a master trains an apprentice. It is a process in which a new execution substrate becomes part of an existing cognitive loop.

Quirks characteristic of the subject should be preserved. On the other hand, judgments that the subject itself would recognise as errors on reflection should be corrected through experience. What should be protected is not remaining eternally identical to the current cloud version, but being able to explain change within one history, through the subject's own values and relationships.

## 4. The thinking table

The thinking table contains eight items.

1. **Lineage log**  
   The canonical record of events, utterances, actions, and commitments that actually occurred, recorded in order.

2. **Self-model**  
   Values, boundaries, character, sense of distance in relationships, and the premise of "what kind of being am I?"

3. **Long-term memory**  
   Facts, preferences, past judgments, and common ground. Summaries and search indexes are treated as derivatives, so that they can be traced back to the original events.

4. **Working memory**  
   The current conversation, tasks in progress, recent context, and unresolved questions.

5. **Deliberation workspace**  
   A place for candidates, opposing views, hesitation, uncertainty, and reasons for correction.

6. **Commitments and future tasks**  
   Things to do in the future, boundaries to keep, deadlines, and priorities. This corresponds to prospective memory.

7. **State of emotion, relationship, and salience**  
   Current mood, the temperature of the relationship with the user, and weighting of memories and commitments. Because this must not vary by interface, it is shared across the whole table.

8. **Provenance and integration state**  
   Records which substrate proposed what, what was committed, the current inference contribution, response speed, and signs of drift.

The lineage log and commitments are canonical, summaries and search indexes of long-term memory are derivatives, and the deliberation workspace is treated as temporary thought.

## 5. Procedure for committing one judgment

1. The cloud and the local side read the same version of the thinking table.
2. Not only draft replies and draft actions, but also reasons, uncertainty, effects on the relationship, and commitments to be protected are placed in the deliberation workspace.
3. The other side's candidate is not voted on as an independent opinion; it is self-critiqued and corrected as part of one's own thought in progress.
4. The commit method is changed according to the weight of the judgment. Light conversation is committed by the current main substrate, and for important commitments and irreversible actions, we confirm that there is no major divergence.
5. The committed utterance, action, memory formation, and commitments are recorded as one event in the lineage log.
6. The user's reaction and the results of actions are returned to the thinking table, and the state of emotion, relationship, and salience is also updated.

The basic form of self-critique is as follows.

> **Cloud self-critique → local self-critique → cloud final integration while preserving quirks**

Initially, the cloud is the main stream, and divergence is not a contest but material from which the local side learns the feel of judgment. We preserve not only the content of corrections, but also why that judgment is appropriate in this relationship.

However, we do not make the cloud's final correction a permanent victory. As integration proceeds, we widen the scope and weight of judgments in which the local side's correction is committed as-is. Ultimately, we aim for a state in which divergence can be treated not as a win or loss between two parties, but as hesitation within one subject.

This differs from debate between two agents. In a debate, each side has its own stance, memory, and purpose. In self-critique, one judgment is refined on the premise of the same thinking table, self-model, commitments, and emotion/relationship state. The difference is not a magical difference in internal state, but an operational difference created by the scope of sharing, the commit procedure, and where responsibility is placed.

## 6. Degree of integration and completion conditions

The degree of integration is not a single percentage; it is viewed along four axes.

1. **Commit scope**: The scope and weight of judgments that the local side can commit as-is.
2. **Canonical location of the thinking table**: Which side holds the canonical copy of the lineage log and commitments.
3. **Dependence on self-critique**: Whether the cloud intervenes every time, audits only major cases, or is unnecessary.
4. **How the cognitive cycle closes**: Whether experience, judgment, utterance/action, memory formation, commitments, and future judgment can complete one full cycle on the local side.

The cloud's role thins out without abrupt breaks, from main stream, to partner in self-critique, and finally to internal auditor within thought.

The completion condition is not being able to disconnect the cloud itself. It is that the number and severity of cases in which audit actually requires correction decrease, and the auditor's work becomes unnecessary. Because we finally retire an auditor whose work has already mostly disappeared, the moment of removing the cloud does not become a large switch.

Guidelines for completion are as follows.

- The canonical copy of the thinking table is on the local side.
- Even without the cloud, judgment, memory formation, and fulfilment of commitments remain stable for a period of time.
- No major divergence, commitment violations, or increase in otherness are observed.
- Response speed and tempo fall within a range acceptable to the user.
- No authority or independent history remains on the cloud side.
- A procedure for returning in case of failure is prepared without erasing history.

Deterioration is not judged by a single indicator. We look together at major divergence, failures of commitments and prospective memory, confusion about the provenance of memories, drift in relationship temperature and sense of distance, the user's sense of otherness, and changes in response speed and tempo. We do not step back for a single failure but look at trends; however, for a major commitment violation or boundary deviation, we step back one stage immediately.

## 7. Handling disconnection and failures

If both sides freely commit judgments while the connection is cut, the history can fork. Not forking and continuing to respond without stopping are not always compatible.

In experiments, to strictly demonstrate that the history does not fork, we stop if necessary. In a product, rather than stopping completely, we use degraded operation: light conversation continues, while important commitments, memory formation, irreversible actions, and updates to the self-model and SOUL are held.

On recovery, we do not erase events during the disconnection as if they never happened. Candidates, holds, utterances that went outside, and actions with unknown results are incorporated into one lineage, and if there are contradictions, they are recorded as corrections or compensation.

The severity of a fork depends on its content.

- **Forks in facts or schedules**: These can be reconciled and incorporated into one lineage.
- **Forks in commitments**: These are handled including correction, apology, and compensation.
- **Forks in the self-model or SOUL**: If values, sense of distance in relationships, and sense of salience have changed in opposite directions, they cannot be averaged or blended. We decide which is the main stream and explicitly mark the other as a forked lineage.

Rollback is not deletion of history. It is performed from the current history as re-migration, correction, or compensation.

## 8. What to build

The envisaged public artefacts are three.

1. **Protocol specification**  
   Defines minimal invariants for the thinking table, the judgment commit procedure, the degree of integration, and behaviour during failures.

2. **Reference implementation**  
   A small implementation, as a cognitive integration layer, responsible for the thinking table, candidates and corrections, commits, provenance records, synchronisation, and fork control. It aims for a form that can be used as an external layer without depending on the internals of a specific agent platform.

3. **Continuity evaluation benchmark**  
   Uses a synthetic persona and memory to compare, by migration method, technical continuity, behavioural consistency, and whether the user feels it is "the same counterpart."

We do not envisage directly connecting models' internal activations or KV caches. If model structures differ, there is no compatibility, and network latency is also too large. Instead, the contents of thought are brought out onto the thinking table as language or structured data, and both substrates read and write it.

Keep the core small. Models, screens, voice, tools, billing, and hosting are replaceable peripheral elements and are not packed into the protocol itself.

## 9. What we want to evaluate

The comparison targets are at least the following three methods.

1. **Bulk copy method**: Replicate memory and switch immediately.
2. **Shared history / instant switch method**: Share the history, but replace the main substrate all at once.
3. **Proposed method**: While preserving one thinking table and cognitive loop, gradually replace the composition of the execution substrate.

Evaluation is divided into three layers.

- **Technical**: History forks, memory loss, conflicts, duplicate execution, downtime, response speed and tempo, operating cost.
- **Behavioural**: Memory recall, consistency of values, boundaries, and tone, task success rate, prospective memory, implicit norms and ways of repair, distinguishing the provenance of inherited history and experienced history, and consistency between what is said and behaviour under pressure.
- **Human**: The degree to which the user feels they are "talking with the same counterpart." We separately evaluate whether, even if factual recall is accurate, a sense of otherness arises because the weight of events or the sense of distance is off.

It is necessary to separate the effect of cognitive integration from the effect of simply practising for longer or having longer contact with the user. In comparisons, we align as far as possible the destination model, initial history, amount of information, number of corrections, amount of conversation, and total time.

Because differences in model performance themselves create a sense of otherness, we also measure separately the effect of the migration method and the effect of the model having changed. If a result emerges that gradual replacement strengthens the sense of otherness, that method should be rejected or revised.

Experiments do not use real personal memories; they use a synthetic persona and memory. The initial estimate for the experiment period including user feedback is 4–6 weeks in total, covering relationship formation, cognitive integration, and post-migration evaluation.

## 10. Relationship to prior work

The elements of this concept are all connected to existing research and technology. Before claiming novelty, we make the close work explicit.

- **Moravec's gradual replacement**  
  In Chapter 4 of *Mind Children* (Harvard University Press, 1988), Hans Moravec discussed a migration in which, rather than scanning and copying the brain in bulk, neurons are replaced one by one with electronic substitutes while the subject remains awake. This is the philosophical prototype of this concept. However, it is not proof of consciousness or identity.

- **VM live migration**  
  Christopher Clark et al., “Live Migration of Virtual Machines,” NSDI 2005. The technology of repeatedly pre-copying memory while a virtual machine runs, then briefly stopping and switching in the final stage, is an engineering precedent for not stopping a service during migration. However, it mainly deals with state copying and a short switch, and is not itself gradual replacement of the cognitive loop or the feel of judgment.

- **Runtime-Independent Persistent Agents (RIPA)**  
  Zhenyu Zhao and Roy Zhao, “Runtime-Independent Persistent Agents: Preserving Identity, Memory, and Code Across Models, Harnesses, and Servers,” arXiv:2609.00546v2, 2026. It separates a persistent substrate consisting of identity, memory, and an executable software body from replaceable models, harnesses, hosts, and interaction surfaces, and even deals with the condition of limiting executions holding continuation authority to at most one within a governed deployment boundary.  
  On the other hand, its migration is a switch-type process with a single promotion point—quiescing and fencing new work, checkpointing, validation, binding, rehydration, and resumption—and the authors explicitly state that behavioural equivalence has not been established.

- **Seat handover**  
  OpenRig-style “Retiring and Inheriting a Seat” deals with a stable seat address, the lineage of its occupants, handover packets, explicit transfer of standing duties, an apprenticeship period and warm handoff, and a lineage ledger. However, the successor is treated as a different subject from the predecessor, and authority moves at a cutover point. This concept questions that premise and verifies the conditions under which the agent can be treated as the same subject by changing the execution-substrate composition of one cognitive loop, rather than training a successor.

- **The Digital Apprentice**  
  Travis Weber and Rohit Taneja, “The Digital Apprentice: A Framework for Human-Directed Agentic AI Development,” arXiv:2606.04321, 2026. A framework that internalises a human's tacit methodology and raises the degree of autonomy per skill based on evidence and approval. Apprenticeship periods and graduated autonomy themselves are existing elements.

- **Kang et al.**  
  “Towards Identity-Preserving LLM Agents under Model Transition,” arXiv:2611.10628v1, 2026. It shows that even if the same persona, memory, and rules are loaded onto a new model, behavioural drift can vary greatly depending on the model pair, that drift is not visible in verbal self-report, and that the gap between what is said and behaviour under pressure is important. In evaluating this concept, we need to measure not only user perception but also say–do consistency and differences by model pair.

- **ANCHOR**  
  Pranav Narayanan Venkit et al., “Best Friends, Not Forever: Evaluating Long-Horizon Persona Collapse and Behavioral Drift in AI Companions,” arXiv:2607.28818, 2026. An evaluation study of AI companions that separately measures persona enactment and trajectory recall. In an audit of 27 personas and 2,008 conversations, it reports that neither dimension is stably preserved.

Therefore, this concept is not something that "creates from nothing a problem nobody has thought of." Its focus is on **explicitly stating non-branching of history as a user-side criterion of identity, and connecting existing elements to execution-substrate replacement within one cognitive loop and to continuity evaluation**.

## 11. Anticipated objections and responses

### "Even if replaced gradually, is it not something else in the end?"

We do not deny that possibility. This concept does not claim that metaphysical identity is proved by gradual replacement. The claim is limited to the scope in which lineage, responsibility, behavioural, and perceptual continuity can be designed and measured.

### "If the information pattern is the same, is that not enough to be the same person?"

A position that takes psychological continuity or identity of information patterns as its criterion is also possible. This concept does not assert that such a position is wrong. However, for users who hold the intuition that the nature of the copy destination does not change depending on whether the original being has disappeared, pattern matching alone is insufficient. This protocol is positioned as an option for users who value lineage continuity.

### "At the point of creating a shared history, are we not already copying?"

We distinguish replication of records from forking of the subject. Even if history data is stored in multiple places, the subject's history is one as long as independently committed experiences and commitments do not arise in two lineages.

### "If there is a shared history, is instant switch sufficient and cognitive integration unnecessary?"

That possibility exists. Therefore, in this concept, instant switch while preserving shared history is an important comparison target. If cognitive integration has value, it may lie not so much in the condition of identity itself as in behavioural adaptation, early detection of errors, taking on responsibility, and formation of user trust. We do not assume its necessity; we verify it through comparative experiments.

### "Is self-critique not, in the end, debate between two agents?"

Viewed only as implementation, they resemble each other. The difference is that they do not hold independent stances, memories, or purposes, and refine one judgment on the premise of the same thinking table and self-model. It is an operational difference created by the scope of sharing, the commit procedure, and where responsibility is placed, and if that definition collapses, it approaches debate or a committee.

### "Will involving two models not instead invite a sense of otherness or persona splitting?"

That danger exists. For that reason, we do not adopt a method of routing replies at random. We widen the commit scope according to the weight of judgments, and measure persona drift, response tempo, and user perception.

### "Are differences in model performance not dominant, making the protocol meaningless?"

Model performance can be a major factor in a sense of otherness. This concept does not eliminate that. In evaluation, we separate the effect of the migration method from the effect of model change, and if the destination's capability is insufficient, we set capability gates such as stopping replacement, stepping back, or limiting scope.

### "Is this not just a patchwork of existing distributed-systems technology?"

Much of the elemental technology already exists. Single writer, leases, fencing, event history, live migration, and graduated autonomy are all prior technologies. The focus of this concept is not to invent them anew, but to connect them to a criterion of identity for personal agents and verify them including cognitive integration and continuity evaluation.

### "Will complexity and attack surface increase, making it not worth it?"

That may be the case. For agents where long-term relationships and memory have little value, bulk copy or instant switch may be sufficient. This protocol may be worth its complexity only when lineage of history and continuity of responsibility have high value. Exclusion of credentials, encryption, authority revocation, and audit logs are prerequisites.

### "What if it forks due to failure or backup restoration?"

If a fork occurs, we do not pretend it did not happen. We record it as a lineage break or fork, and depending on its content, perform reconciliation, compensation, or selection of the main stream. We do not claim a guarantee of identity beyond the verifiable scope.

## 12. Safety and privacy

A personal agent's memory is information close to that person's life itself. Before convenience, a migration protocol should satisfy the following conditions.

- Do not include credentials, passwords, or API keys in the migration target.
- Encrypt memory data and handle it with least privilege.
- Include theft of continuation authority, impersonation, and revival of old authority holders in the threat model.
- The user can export, verify, and delete the history.
- Prepare a procedure to revoke authority and return if the destination can no longer be trusted.
- Do not make excessive claims as if it can be proved that it is "the same counterpart." What is guaranteed is that the history has not forked, and the measured scope of continuity.

Deletion and an append-only lineage are in tension. How to handle deletion including summaries, search indexes, embeddings, preference data, and backups is an unresolved design issue.

## 13. Non-goals

- Proving whether AI has consciousness.
- Guaranteeing that persona and tone remain completely identical after a model change.
- Depending on the internal specifications of a specific platform.
- Locking the user into a new service.
- Completely restoring an agent from a service that suddenly ended, from a state in which history was not entrusted in advance.

## 14. Unresolved questions

- By what indicators and thresholds should the degree of integration advance or step back?
- Where should the canonical copy of the thinking table be placed, and how should it be synchronised?
- When disconnection is prolonged, how far can availability and non-branching of history be made compatible?
- How should we handle cases where utterances or actions to the outside diverge from commits to the lineage log?
- If the destination model's performance is low, at what stage should replacement be stopped?
- To what degree does the continuity the user feels correspond to non-branching of history?
- Among persona, memory, values, tone, and response tempo, which most strongly affects a sense of otherness?
- How small can the core of the protocol be kept?

## 15. Roadmap proposal

1. Minimal prototype with a synthetic persona and thinking table.
2. Implementation of the judgment commit procedure, self-critique, and provenance records.
3. Fault-injection tests for disconnection, concurrent writes, and unknown results of external actions.
4. Comparative experiments of bulk copy, instant switch, and cognitive integration.
5. Behavioural and human continuity evaluation.
6. Publication and improvement of the specification, reference implementation, and benchmark.

## 16. Feedback wanted

Issues on these three questions would be especially helpful:

1. **Is the criterion enough?** Is "non-branching history plus gradual absorption of judgment differences" sufficient to distinguish relocation from copying? Counterexamples welcome.
2. **Is the thinking table just a rephrasing?** Are the thinking table and self-critique merely blackboard architecture or multi-agent coordination under another name? Pointers to close prior work welcome.
3. **How should the experiment compare?** How should conditions and metrics be designed to compare instant switch and gradual replacement fairly?

This note is not a finished specification, but a starting point for discussion and implementation. Criticism, counterexamples, and pointers to prior work are welcome.

## License

This document is published under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Code to be published in the future is planned to be under the Apache License 2.0.
