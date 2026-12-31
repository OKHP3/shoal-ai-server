# Agentic Endpoint Orchestration

**Research concept | December 28, 2026 | Revision 0.4, December 31, 2026**

*Jamie Hill · OverKill Hill P³*

SHOAL started with one local machine serving AI models to every screen. What if that intelligence could also coordinate work across authorized physical computers?

This proposal starts with permission. The owner of each device decides whether it takes part, what may be seen and whether anything may be controlled. Within those limits, it explores a local-first control plane that routes tasks to independent endpoints, observes their progress, and returns meaningful exceptions to a human operator. It builds on the documented [SHOAL architecture](naming-and-content-plan.md), [Mac Studio Local AI Workbench](https://github.com/OKHP3/mac-studio-local-ai-workbench) and [Infusing a Soul](https://github.com/OKHP3/infusing-a-soul).

**Status:** This is a dated architecture and research proposal, not a shipped feature, operating service, product launch, security certification, or claim of invention of hardware KVM. No integrated AEO prototype, real device compatibility test, or managed deployment has been completed as part of this research. Two early tests have been run, both on made-up screens only. [The first observer failed](#first-result-the-synthetic-observer-failed-december-30-2026), and [a rebuilt one passed](#second-result-a-rebuilt-observer-passed-december-31-2026).

**What changed in revision 0.4:** This revision adds the second test and its limits. It also corrects the device table, which could be read as saying that the first test used the author's own computers. Neither test used a real computer.

**What changed in revision 0.3:** Revision 0.3 added the result of the first test and kept hardware on hold because of it. [Revision 0.3](https://github.com/OKHP3/shoal-ai-server/blob/815359bdea2b72714a0e98a72ce0c8911b515ccd/docs/agentic-endpoint-orchestration.md) stays in the repository history.

**What changed in revision 0.2:** Revision 0.1 put authorization after the prior art and the architecture. Revision 0.2 moved it to the front, treated "no added software" as a compatibility property beneath it, and added a permission check to the architecture. It also added kvm-eye, Herdr and Comet Q to the prior art, narrowed the claimed gap to match, and corrected product details against current documentation. [Revision 0.1](https://github.com/OKHP3/shoal-ai-server/blob/78d62022cd0e8768f535e44821cedeea30d204e1/docs/agentic-endpoint-orchestration.md) stays in the repository history.

## Permission comes first

AEO is for machines whose owners have said yes. That decision comes before the hardware, the model and the agent, because each of them acts on authority that somebody has to grant. For every device, the questions are who can say yes, what exactly they've agreed to and how they can take it back.

The bar below is this project's own rule. It isn't a legal standard, and it isn't legal advice.

### Who can authorize a device

| Device | Who can say yes | Place in this research |
| --- | --- | --- |
| A personal computer you own | You, for the device and your own information on it. Someone else's information on its screen, such as a work account, still needs that party's approval | The only devices planned for the first hardware stage, running synthetic tasks. The screen tests so far used no real device |
| A personal computer that belongs to someone else | Its owner, plus anyone else whose accounts or information would be visible | Outside that first hardware stage |
| Test lab equipment | The lab's owner, for approved tests on equipment that holds no unrelated production or customer data | A possible later setting |
| A computer an employer issued | The employer, through whoever it has made responsible for that decision. The person who uses it can ask, but can't approve on the employer's behalf | Unsupported without that approval |
| A computer a client provided | The client, in writing, naming the agent and how the client's information will be handled. Handing over the laptop isn't that approval | Unsupported without that approval |
| A computer a school manages | The school. A student or a family can ask, but can't approve on the school's behalf | Unsupported without that approval, and no real education records in any case |

Later settings could also include assistive use that the person controls and IT support that follows the device owner's own procedures. Each would need its own approval first.

### What counts as permission

Permission is a record made before anything is connected. It answers six questions:

1. Who granted it, and by what authority?
2. Which device does it cover?
3. Does it allow observing only, or controlling too?
4. Which agent, model and outside provider may process what the screen shows?
5. What may be kept or sent elsewhere, and for how long?
6. When does it end, and how can the owner withdraw it?

None of these is permission, alone or together:

- having the device in your hands, or being able to plug a cable into it
- having a valid login
- finding no policy that names this kind of hardware
- an instruction that appears on the screen, or a plan the agent wrote
- silence

If the record is missing, expired or unclear, the endpoint is unsupported and stays disconnected. The next step is to ask the owner, or to use an integration the owner already approves. It's never to look for a route the owner hasn't noticed, and the bridge shouldn't be hidden from them.

### Observing and controlling are separate grants

Permission to watch shouldn't carry the ability to type, and hardware doesn't always make that split. JetKVM [documents a View role](https://jetkvm.com/docs/using-jetkvm/agents-and-api) whose only agent tools are screenshot and zoom. NanoKVM-Go [documents a single key](https://github.com/sipeed/NanoKVM-Go/blob/main/docs/mcp-usage.md) that authorizes every enabled tool, input included. The first is a candidate for a read-only observer. The second isn't one by itself.

Stopping needs the same care. When a person takes control on a JetKVM, the agent loses the keyboard and mouse, but the documentation says it can still take screenshots, switch the power and mount disk images. Withdrawing permission therefore means revoking the agent's token or disconnecting the bridge, not only taking back the keyboard.

### No added software is a compatibility property

An external bridge can reach a compatible machine's display, keyboard and mouse input without adding software to it. That helps when the target runs a system the agent doesn't support, sits at a boot screen or is a clean test machine that shouldn't change. It says nothing about whether the connection is allowed.

If you can't install software on a machine because someone else manages it, that's a reason to ask them, not a gap for this design to fill. The bridge is also a device in its own right, and the owner may already have a rule for it. Microsoft's Intune documentation, for example, [shows administrators how to block USB devices](https://learn.microsoft.com/en-us/intune/device-configuration/settings-catalog/restrict-usb) that they haven't specifically allowed.

So the order is fixed. An approved native integration comes first, an external bridge comes second where the owner has approved one, and where there's neither, there's no connection. Where the owner runs an approved agent of their own, the conductor should receive its status rather than the underlying material.

### Handling what the screen shows

Being able to view, photograph or transmit a screen are distinct information-handling activities. A person's access does not automatically authorize an external processor, another model provider, automated actions, or transferring material into a shared memory. Local inference can reduce some external processing but does not by itself establish confidentiality.

The observer should see only permitted information, use minimal retention, treat on-screen content as untrusted, preserve device isolation and expose immediate human takeover. A status indication is not an authorization or a proof of completion. A read-only capability must not silently enable input, power, virtual media, or storage operations.

Specific obligations depend on the actual deployment and agreements. For product development, the FTC's [App Developers: Start with Security](https://www.ftc.gov/business-guidance/resources/app-developers-start-security), dated May 2017, is a starting point. The proposed examples do not use employer, client or student records.

## The problem

A traditional KVM lets one human use several computers with one keyboard, monitor and mouse. It reduces the number of peripherals, but it does not solve the cognitive cost of checking which computer needs attention.

Consider a desk with a permanent local inference host, a portable Mac and a Windows workstation. Work can proceed independently on each device. A human managing several assistants might repeatedly switch screens to discover that one job is still running, another is waiting for a decision and another may have finished. An agentic conductor could potentially reduce that overhead.

The question is not simply whether a model can click a button. It is whether a coordinator can maintain trustworthy task state across authorized independent devices and identify the decisions that merit human attention.

All three machines on that desk belong to one person, who could install software on any of them. Leaving the targets unmodified is a deliberate test condition, because it shows how much ordinary display and input can support on machines the owner has already approved. Existing sanctioned native connectors are preferable where available and suitable.

## SHOAL's evolution

The original architecture remains intact: shared local inference, client access through a browser, optional authorized agent integrations and explicitly reviewed remote access. The proposed evolution has three distinct constituent concerns:

| Concern | Role |
| --- | --- |
| [Mac Studio Local AI Workbench](https://github.com/OKHP3/mac-studio-local-ai-workbench) | Documented reference compute, storage, model and recovery research |
| [Infusing a Soul](https://github.com/OKHP3/infusing-a-soul) | Persona architecture, context, procedures and evidence of task-oriented workflows |
| Agentic Endpoint Orchestration | Proposed task, agent, model and physical endpoint routing |

SHOAL becomes the architectural umbrella linking the concerns. This proposal does not merge repositories or reclassify prior implementation evidence. It does not change operational configuration or provide a new runtime.

The reef is shared intelligence. Some fish may also participate as independently authorized execution endpoints. The shoal is their coordination pattern. The ocean remains an optional, separately approved resource.

## Existing technologies and prior art (December 28, 2026, updated December 30)

The idea should be compared with the best available precedents, not with an outdated conception of remote desktop. The targeted research review found that several building blocks are already technically mature enough to deserve evaluation. Some of the most striking overlaps emerged only after the initial theory was articulated. This improved the proposal: instead of building everything again, there is room to make the coordination layer more useful. The following descriptions are based on the vendors' and maintainers' documentation retrieved December 28 and 30, 2026; they have not been independently demonstrated on the author's hardware.

### KVM is a transport, not the product thesis

A KVM manages interaction with the physical display and input devices of a computer. A conventional desktop switch may connect multiple targets to one human-operated monitor, keyboard and pointer. Many switches select one active computer at a time. For example, the [PiKVM Switch documentation](https://docs.pikvm.org/switch/) describes switching among systems connected through its hardware. This solves a different problem from collecting independent observations from several targets at comparable times. Switching is useful for sequential intervention; it is not equivalent to concurrent observation.

An external KVM-over-IP endpoint typically receives the target's display output and connects to the target through an ordinary compatible input interface. One or more viewing or control clients may then access the KVM over an authorized network path. The target does not need a new remote desktop agent solely to present its display and accept keyboard or mouse events. That does not mean every target configuration supports every such device, that the target has no relevant system settings, or that any external observation is automatically permitted. Physical device access, the target owner's controls, compatible hardware, firmware behavior, sleep state and existing software may all matter.

A second approach uses a directly connected bridge and the display and peripherals of another computer, rather than a networked KVM appliance. [NanoKVM-USB](https://wiki.sipeed.com/hardware/en/kvm/NanoKVM_USB/introduction.html) and [Openterface Mini-KVM](https://openterface.com/minikvm/) are useful examples of this product class. Openterface also publishes connection instructions for its [KVM-GO](https://docs.openterface.com/products/kvmgo/how-to-connect/). Their relevance is the ability to reuse the operator's existing computer as the human interface to a second machine, not a guarantee that all combinations work with one cable or that these products offer a multi-agent supervisor. In this model the added software runs on the control host or the bridge, not on the target.

A single USB-C connection is desirable because it reduces cumbersome cables and peripherals, particularly when many laptops sit together. Existing USB-C KVM products provide evidence that a compatible target can route display and input over a single connection. For instance, the [StarTech USB-C KVM with power delivery](https://www.startech.com/en-us/products/c2-h46-uc2-pd-kvm) demonstrates that form of consolidation. The [USB-IF connector overview](https://www.usb.org/sites/default/files/D1T1-2%20-%20USB%20Type-C%20System%20Overview.pdf) and [DisplayPort Alt Mode overview](https://www.usb.org/sites/default/files/D2T1-4%20-%20VESA%20DP%20Alt%20Mode%20over%20USB%20Type-C.pdf) both from 2019, help explain why the shape of a connector alone is insufficient to determine its behavior. A device may support a particular combination of USB roles, video transport and charging, or it may not. The proposal calls for an active bridge that the device's owner has approved: an ordinary passive cable between two computers is not itself a KVM. Compatibility testing must precede any hardware claims.

Concurrent visibility has its own established precedent. [ATEN CM1284 desktop KVM](https://www.aten.com/us/en/products/kvm/desktop-kvm-switches/cm1284/) provides a four-input multi-view approach, and its documentation describes combining multiple video sources in a single view. A human can observe several screens without switching a single active display. It is reasonable to treat this as a baseline against which attention-management software must add value. GL.iNet's [Comet Q page](https://www.gl-inet.com/en-us/products/gl-rmq1/) advertises viewing several Windows, macOS and Linux screens simultaneously through its KVM hardware, so the same baseline now exists in networked form. If an AI-enhanced dashboard only duplicates this multi-view experience with a different graphical style, the results will not justify a new product thesis.

### JetKVM, NanoKVM-Go and existing AI control

[JetKVM for AI agents](https://jetkvm.com/agents) explicitly describes attaching an agent to a physical computer via the bridge and its built-in MCP service. Its [official agent and API guidance](https://jetkvm.com/docs/using-jetkvm/agents-and-api) describes a local-network connection, token creation, roles, and mechanisms that prioritize human control of the input path. Its View role gives an agent two tools, screenshot and zoom. Its Control role adds keyboard, mouse, power and disk-image functions. This is direct prior art for an AI being able to see and operate a target computer without a newly installed target-side agent.

There is an important difference between supporting a control operation and having a complete policy for its use. JetKVM's feature set extends beyond the actions needed for this study. Virtual media, power control and a terminal that depends on an additional target-side service are not initial AEO requirements. Human takeover is also narrower than it sounds. JetKVM documents that while a person has control, the agent can still take screenshots, switch the power and mount disk images. Device-level permissions and a complete stop plan need distinct treatment.

The [NanoKVM-Go project](https://github.com/sipeed/NanoKVM-Go) is even closer to the original single-cable idea. Its maintainers describe capturing compatible USB-C video and presenting ordinary input interfaces, plus an optional MCP service for external agents that is off by default. The same cable can also present a virtual USB drive and a virtual network adapter to the target. The Go+ variant introduces on-device intelligence and screen-context history, marketed as Memory Fabric and Screen Timelapse. The documentation for [MCP usage](https://github.com/sipeed/NanoKVM-Go/blob/main/docs/mcp-usage.md) also cautions that one API key grants every enabled capability, input included. That is a reason to evaluate the actual permission surface of candidate hardware, not to assume a screen-reading function is a safely restricted read-only API merely because it is a screenshot function.

This materially changes the novelty analysis. Single-cable control is not uniquely the author's idea. AI-accessible keyboard/video/mouse hardware is no longer a purely hypothetical concept. OCR-based screen context and historical recording exist as product features. A proposed integration must explicitly acknowledge these advances and avoid repeating them where established solutions can be used. More fundamentally, a hardware solution that includes many convenient peripherals has a greater authority surface than the initial research requires. AEO's first experiment should scope the bridge to the observation its owner approved and reject uncontrolled storage, power, network or other capabilities rather than enabling every available option by default.

The remaining gap is narrower than hardware or multi-machine viewing. A person using an AI-capable bridge can potentially delegate a task involving one system. Existing consoles, including kvm-eye below, already show several systems in one place, and Herdr already lists which terminal agents need an answer across machines reached over SSH. AEO asks whether the operator can get that same kind of list for work that's visible only on an authorized screen: tie what a screen shows to a particular assignment, judge whether the evidence supports completion, and receive only the exceptions that belong to them, all inside each owner's permission. This is a workflow and state-management hypothesis, not a new claim about electronics.

### Common interfaces and local orchestration precedents

Several open-source projects are already moving beyond individual appliances. [HandsOn](https://github.com/auxten/handson) proposes a common MCP-based interface for different computer-control backends, including hardware KVMs and native macOS tooling. [AgentKVM](https://github.com/iamtwz/AgentKVM) describes an early-stage CLI that lets agents interact with physical targets through KVM hardware, with NanoKVM-USB supported today and other devices planned. [KVM Automation](https://github.com/mantis5x5/kvm-automation) documents a shared interface and fleet configuration with read, input and power tiers enforced per device, audit logging and skills. Its maintainer reports live testing on GLKVM hardware only so far. These projects should be studied before proposing a new generic device abstraction. They further weaken any claim of novelty about supporting more than one KVM device.

[kvm-eye](https://github.com/gallez-tech/kvm-eye) comes closest to the observation half of this proposal. Its README, at version 0.7.0, describes one web console for several computers with live previews, video from JetKVM, USB capture and other sources, the option to add a machine with no input path, and local text recognition. It also describes viewer, operator and administrator roles, owner approval of an operator's power actions that lapses after a minute, and a control that stops all input sent through it to a machine. An agent connects to a specific machine over MCP. Two documented limits matter here: every account can see every machine, and its live JetKVM video has been tested only against a simulated device. The README does not describe assigning tasks to machines, verifying that an assigned task is finished or queuing exceptions across machines. This comparison comes from reading the documentation, not from running the software. A later AEO prototype should start from kvm-eye or measure itself against it.

[Herdr](https://github.com/herdrdev/herdr) comes closest to the attention half. Its README describes a terminal runtime for coding agents that marks each one as working, blocked or idle, tells the operator when one stops and needs an answer, and combines local agents with those on saved SSH machines in one list. It works through terminals and SSH rather than a screen. Where the owner approves that access, it's the more direct choice, and an external bridge adds little.

[OtherU's Framework Desktop and JetKVM reference architecture](https://www.otheru.com/docs/hardware-framework-jetkvm/) is another meaningful precedent: it combines local inference hardware with a separately controlled target through external KVM. Its [architecture overview](https://www.otheru.com/docs/architecture-overview/) identifies Hermes as the agent layer and Ember as inference, and its [product status](https://otheru.com/docs/products-and-status/) distinguishes available components from earlier concepts. Its KVM is optional. This reinforces the feasibility of composing an existing agent framework with a separate physical access transport. It does not establish that its particular Linux deployment applies unchanged to the author's Mac systems, or that it already solves the cross-endpoint attention hypothesis.

A valuable competitive research exercise is to ask each precedent about the proposed behavior instead of simply collecting product names. Does it identify the target, its owner and what that owner approved? Can it distinguish two concurrent sessions? Can it link a task to independently verified completion evidence? Does it classify a visible prompt as awaiting human input without leaking the prompt's contents? Does it recognize that a stale, black or unchanged screen is not proof that a task has stopped? Can the human take over one target without disrupting the others? Can a device be observed without allowing input? Do different execution environments retain separate credentials and logs? Is the API intended for UI automation only, or broader external device access? Is the capability documented, shipped, observed, or only on a roadmap?

These are the questions that need answers before choosing a technology. A common interface could be enough if an existing implementation meets the requirements. It would be a mistake to introduce a new adapter project solely because the author would enjoy designing one, if it would merely reproduce a mature ecosystem. AEO should emphasize the additional evidence and coordination that only the new layer contributes.

### OpenAI Skydive: real-time computer use advances

[OpenAI's Skydive announcement](https://openai.com/index/meet-skydive/) describes a desktop computer-use experience that continuously streams information from the screen and provides real-time interaction through voice or text. OpenAI reports that response time is seventeen times faster on its default tier and twenty-six times faster on its fastest tier than the same model using ChatGPT's existing computer-use feature. Those are vendor-reported relative response-time results, not a universal claim about total task-completion time on every workload. The [Skydive system-card addendum](https://deploymentsafety.openai.com/gpt-6-1-terra/introducing-skydive) discusses the distinct safety monitoring required for faster interaction.

Skydive launched on macOS on December 14 and became available on Windows on December 18, according to the updated announcement. The [OpenAI help documentation](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows) describes the desktop app, the screen and input permissions it needs on a Mac, and limits by plan and region. It represents a different layer from a KVM bridge: Skydive is software computer use on an authorized endpoint with the required runtime access. It is not a single-cable KVM product or a documented general-purpose fleet orchestrator without target-side software.

The inference for SHOAL is that computer use is becoming more natural and responsive and may allow a person and an agent to cooperate fluidly. If human input remains authoritative and computer use advances, a product designer can shift discussion from "will an AI ever use a graphical interface?" to "which environment should perform which approved action, how should multiple activities be observed, and when does the human need to intervene?" Faster input is useful, but it also increases the importance of controlling scope and stopping actions. A system that can act quickly and confidently on the wrong target is not a more useful system.

The role for Skydive in the hypothetical multi-device system is not settled. It is conceivable that an authorized computer-use interface on the orchestrator could interact with a separately permitted KVM viewer that displays a target. That possibility does not imply endorsement, technical support or permission for every use. No test of that setup was performed here. Alternatively, an endpoint's explicitly approved native agent could remain the executor, with the central layer coordinating through an approved interface. The architecture should be agnostic to those choices when they are supported, not locked to a specific target automation product.

### OpenClaw: a gateway and community ecosystem

Peter Steinberger's own [account of OpenClaw and joining OpenAI](https://steipete.me/posts/2026/openclaw) explains that OpenClaw grew from a personal experimentation project. His [agentic engineering article](https://steipete.me/posts/just-talk-to-it) discusses working with coding agents, exploration, planning and incremental implementation. The relevant lesson is that he acted on a personal interest, used available engineering tools, and established a useful capability whose governance evolved with broader adoption.

Current [OpenClaw gateway architecture](https://docs.openclaw.ai/concepts/architecture) places a persistent Gateway at the center of channel connections, session and provider routing, agent execution and device coordination. The [nodes documentation](https://docs.openclaw.ai/nodes) describes paired companion devices and their approved capabilities; the [remote node host documentation](https://docs.openclaw.ai/nodes/node-host) explains a software-based path to remote execution. Node pairing is an authorization event with a particular network and policy model. Physical KVM integration would therefore be an alternative or complementary endpoint mechanism, not merely a renaming of native nodes.

The [OpenClaw Foundation announcement](https://openclaw.ai/blog/introducing-openclaw-foundation) documents the project's independent stewardship, including continued support from contributing organizations. The [main repository](https://github.com/openclaw/openclaw) describes its community-oriented open-source development and contribution pathways. OpenAI is one of the foundation's major donors, and Steinberger leads a team there called Claw Labs that works on shared product improvements. The project remains MIT licensed under the foundation's stewardship, so neither fact makes it a proprietary OpenAI product. Its trajectory shows that a community ecosystem may mature far beyond an original personal experiment.

For AEO, existing OpenClaw capabilities are potentially reusable in several ways: conversations or queues at the Gateway; model selection; packaged skills; device coordination; and plugin-based integration. This makes it a potential host for an orchestration experiment. The host should not be confused with the physical endpoint, and knowledge residing in a Gateway session must not be accidentally shared among different client environments. Independently approved device scopes, identity and data boundaries are prerequisites to any managed-environment exploration.

### Hermes Agent: experience accumulation and multi-machine support

[Nous Research's Hermes Agent repository](https://github.com/NousResearch/hermes-agent) describes an open-source agent designed to accumulate experience through memory and skill creation, manage multiple tools and models, and operate across different interfaces and terminal backends. A built-in experiential learning loop is distinct from automatically retraining the underlying model weights. It can produce useful reusable procedures while still requiring verification of their safety and outcome. The [Nous Research account of its development direction](https://nousresearch.com/a-note-on-our-fundraise) emphasizes open intelligence, user agency, observability and the ability to improve one's own intelligence stack.

Hermes and OpenClaw have converged in many user-facing capabilities; presenting them as permanently opposed technologies is misleading. One grew from a personal assistant reachable through familiar messaging applications; the other from an organization working on open models, tool use and experiential learning. Their current architectures are not reducible to their original use cases. A meaningful evaluation should compare the exact versions and supported extension interfaces, not simply the age of either project.

The [Hermes Agent 1.1.0 release of December 23, 2026](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0) is timely prior art. The release notes describe named SSH machines for remote command and file operations, improved computer-use action planning, a beta Python plugin SDK, more control over per-tool permissions, and continuity across connectivity interruptions. A patch release, [1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1), followed on December 24. The multi-machine feature is an SSH-mediated mechanism, not a declaration that all hardware-controlled targets can be managed without access changes. The desktop computer-use improvements are also documented separately; neither proves a hardware KVM fleet supervisor.

The [Hermes enterprise announcement](https://nousresearch.com/hermes-enterprise-in-microsoft-teams) and Nous Research's public product direction make another distinction clear. Hermes remains open source, with its repository documenting the MIT license; Nous Research also maintains a commercial interest in hosted and enterprise deployment. OpenClaw's current foundation governance and Hermes's company-backed development are different institutional arrangements, not sufficient reasons to conclude that one is inherently superior or that either guarantees a particular commercial outcome.

Hermes is a promising first conversation for the research because its recently announced machine registry and beta plugin SDK create a coherent extension question. Could endpoint identities and task status be abstracted separately from a software-based remote command executor? Could external KVM observations participate in the agent's task lifecycle while staying inside what each device's owner approved? Could a connector be developed independently, using existing interfaces and without adding device-specific concerns to the general agent core? These are more useful questions for maintainers than suggesting a competing assistant or presenting a large unrequested pull request.

### Comparative view: established components versus proposed integration

| Technology | Documented existing strength | Distinction from proposed AEO |
| --- | --- | --- |
| Conventional KVM / ATEN multiview | Human input routing; independent visible sources in suitable products | Screen layout alone does not establish semantic task state |
| JetKVM | Physical observation and control through display, keyboard and mouse; agent API/MCP with a read-only View role | Task ownership, fleet scheduling and exception reporting require evaluation beyond device control |
| NanoKVM-Go / Go+ | Compatible single-cable device bridge, MCP, screen-context capabilities on Go+ | One MCP key covers observation and input; screen extraction is not proof of completed work |
| GL.iNet Comet Q | Single-cable KVM advertised with simultaneous views of several computers | Its product page doesn't mention an agent interface or task state |
| kvm-eye | Multi-machine console with live previews, local text recognition, roles, approvals for power actions and an input stop, plus per-machine MCP | Closest precedent for observation; its README describes no task assignment, completion evidence or cross-machine exception queue |
| Herdr | One list of terminal coding agents, marked working, blocked or idle, across local and SSH machines | Closest precedent for attention; it tracks agents in terminals it runs, not what another machine's screen shows |
| HandsOn, AgentKVM, KVM Automation | Common tool interfaces, physical machine support, fleet features in some implementations | Existing abstractions may be reusable; do not duplicate them without a gap analysis |
| OtherU | Reference design pairing local inference/agent software with hardware KVM | Scope and host compatibility require evaluation; not a proof of the proposed task dashboard |
| Skydive | Fast interactive desktop computer use | Target runtime and permissions are needed for its documented native path |
| OpenClaw | Gateway, sessions, channels, agents, paired nodes, plugins | Native nodes normally require corresponding software; a hardware observation adapter could complement them |
| Hermes Agent | Persistent learning, skills, multiple execution backends, SSH machines, plugin SDK | Existing SSH path is not the same as an independent hardware connection |
| AEO, proposed | Task-centered coordination of authorized physical endpoints and agents | No integrated implementation or measured benefit yet; on made-up screens, a first observer failed and a rebuilt one passed |

The conclusion is neither "this has never been done" nor "nothing is left to do." The component technologies have arrived. Watching several authorized machines from one console has arrived with them, and so has a list of which terminal agents need an answer. What remains to investigate is whether bringing task ownership, completion evidence and exception routing to work seen only on a screen gives a meaningfully better operator experience while each device stays inside its owner's permission. A proof that changes human workload, rather than another demonstration that an AI can click, is the strongest evidence for that claim.

## Proposed conceptual architecture

AEO is not a replacement for the operating system or the application already authorized on a machine. It is a coordination layer around independently functioning environments. Its reference model should have enough detail to communicate the research without conflating a diagram with an implementation. The architecture below is proposed; none of its integrated behaviors has been executed as part of this work.

### Separate the planes

| Plane | Responsibility | Candidate sources or components |
| --- | --- | --- |
| Human intention | Goal, priority, approved scope, review decisions | Human operator and the approved task queue |
| Permission | Which owner approved which device, for observing or controlling, with what data limits and until when | A permission record for each device, checked before every connection and action |
| Coordination | Assign and route work, track ownership, mediate exceptions | Existing Hermes or OpenClaw framework plus proposed task-state layer |
| Reasoning and inference | Interpret permitted evidence and determine a next step | Local or explicitly approved hosted model, selected by workload |
| Identity and procedures | Preferences, persona, reusable method and decision criteria | Infusing a Soul, Skillz, prompt protocols |
| Endpoint access | Authorized observation and input through an existing connector | Native approved tools; external KVM adapter where authorized |
| Execution | Applications and agents actually performing the work | Physical device, native agent, or remote service in its own environment |
| Evidence | Receipt, result, confidence, revision and ownership | Authorized local storage, approved task records, version control for public-safe artifacts |

These planes are logical distinctions, not separate products that must each be written from scratch. A single process could host several planes in a small research example. A future deployment might split them to enforce trust boundaries. The main point is that their responsibilities remain separate even when implementation is compact.

SHOAL is the cross-cutting reference architecture spanning those layers. Its local inference foundation lets several endpoints consume model capability without necessarily duplicating heavy weights. Infusing a Soul provides an example of the identity and method layer. Agentic Endpoint Orchestration extends the model to physical execution. These parts can evolve independently, and a narrative diagram can show the relationship without implying that every interface already exists.

### Reference diagram (proposal)

The diagram below is a proposal, not infrastructure-as-code or executable authorization. In words: the operator gives goals to a coordination layer, which draws on a task and exception queue, an inference router and a set of identity and procedure files. Every path from that layer to a device passes through a permission check. Behind the check sit two observation adapters, one for each lab computer, and a separate approved connector for a possible managed environment. Exceptions come back to the operator. Arrows identify permitted logical relationships, not unrestricted network routes. Each target remains an independent trust environment; the central task ledger contains only metadata explicitly approved for that purpose.

~~~mermaid
flowchart TB
    H["Human operator: goals, review, takeover"]
    C["SHOAL: task coordination and policy"]
    Q["Task state and exception queue"]
    I["Inference router: selected permitted model"]
    S["Identity and reusable procedures"]
    G["Permission check: owner, device, mode, expiry"]
    H --> C
    C <--> Q
    C <--> I
    S --> C
    Q --> H
    C <--> G

    subgraph A["Authorized personal lab"]
      direction TB
      P1["External observation adapter 1"]
      B1["B1: MacBook / existing apps"]
      P2["External observation adapter 2"]
      B2["B2: Windows / existing apps"]
      P1 <-->|"Approved display; input only if granted"| B1
      P2 <-->|"Approved display; input only if granted"| B2
    end
    G <-->|"Within the grant"| P1
    G <-->|"Within the grant"| P2

    subgraph F["Separately approved managed environment (future)"]
      direction TB
      E["Approved connector / task envelope"]
      N["Native authorized agent and applications"]
      E <-->|"Permitted goal and status"| N
    end
    G <-->|"Explicitly authorized interface only"| E
~~~

The two lab targets illustrate the first hardware stage, which hasn't started. The third managed environment illustrates a possible later federated collaboration design, not a deployment recommendation or a mechanism for bypassing a policy. There is intentionally no arrow shuttling data among the different endpoints. The central coordinator sends approved objectives and receives only approved information. Seeing one display doesn't mean the central host can read everything on that machine.

### The routing distinctions

A useful orchestrator must distinguish at least three kinds of selection. Model routing selects a reasoning capability based on accuracy, context, cost, latency, availability and applicable information-handling constraints. Agent routing selects an actor capable of the task, such as a coding agent, a local research agent or a specific organization's approved assistant. Endpoint routing selects the authorized machine or service on which the work will occur.

An agent can reason on one host and perform approved work through an external endpoint. Conversely, a task may be performed entirely by an endpoint's native agent, with the conductor issuing an authorized objective and receiving a permitted status update. A human may choose to perform some tasks directly, including those for which neither automation nor data access is appropriate. Those choices are not interchangeable technical implementation details. They affect privacy, resource requirements, evidence, responsibility and user experience.

The initial design should not require building a replacement for Hermes's agent loop or OpenClaw's Gateway. The more economical research path is to treat them as candidate coordination engines and evaluate whether their existing plugin or tool interfaces can expose the necessary state. If they cannot, a thin independent supervisor can still present a task-centered view without claiming that it is another general-purpose AI framework. Any future system should be replaceable at its integration boundaries, so the operator is not forced to choose a model based solely on the interface they happened to start with.

### Task envelope and evidence record

An illustrative task record could contain an opaque task identifier, a private owner-authorized label, intended outcome, allowed endpoint, authorized executor, declared task category, allowed evidence type, current lifecycle state, last trustworthy observation, next permissible action, and whether human input is required. This record is a design concept, not an instruction to invent a competing live task database. An operator's existing task list should stay the source of truth, and sensitive information should stay in its own environment.

Do not confuse an instruction with an authorization. A task goal is a description of desired work. An authorization record specifies the actual permitted actions and context, granted by the relevant human or organizational authority. A model plan proposes actions but does not enlarge permissions. A screen can contain misleading instructions, stale content or text deliberately written to persuade an observing model to take an action. Information visible through a display or returned by an agent remains untrusted input; it must not be treated as a new instruction from the operator.

A status receipt is different from an artifact. The former states a task's condition using agreed evidence; the latter is what the task produced. A completion notification should be linked to the expected outcome, not merely to a UI indicator or response that says the work is done. A claim might be verified by a visible result in a synthetic workload, an approved application's own success state, or a separately permitted readback within the target's environment. If none is available, the status must remain provisional.

Keep receipts compact. Their design goal is not to collect the richest possible information but the smallest reliable signal appropriate for the operator. A sensitive endpoint may not be permitted to export even certain metadata, and an opaque identifier can still disclose sensitive facts in context. The authorization model must explicitly establish which fields may leave a boundary. Where information cannot leave, the conductor should not create a workaround. It should instead surface that the integration is unavailable or ask the operator to review within the approved environment.

### Visual state vocabulary

For a first observer, the task lifecycle can be deliberately small.

| State | Evidence requirement | Response |
| --- | --- | --- |
| Running | Fresh authorized observation consistent with known synthetic activity | Quiet; retain a minimal state update |
| Completed candidate | Visible indication suggests the assigned objective is complete | Verify by an allowed check; promote only with evidence |
| Verified complete | Known success criterion independently supported in scope | Present a concise receipt once |
| Blocked | Fresh evidence of a failure or inaccessible required dependency | Present the reason and permitted next action |
| Human decision | Fresh indication of a decision only the operator may make | Route to the right person and preserve takeover |
| Idle / unknown | No reliable evidence of current task progress | Do not infer failure or success |
| Not permitted | Permission is missing, expired, withdrawn or doesn't cover the request | Stay disconnected; report the endpoint as unsupported |
| Endpoint unavailable | Connection, freshness or visibility problem | Mark observation unreliable; distinguish from task status |
| Paused by operator | Human has stopped or taken control | Cease automated actions, preserve only allowed state |

A distinction between task status and observation status is essential. A running job may be invisible. A task may complete while the display is unavailable. A monitor that sleeps could interrupt visual observation without interrupting work. An application may show a seemingly final success message for a different task. There may be a stale image from moments earlier. Confidence cannot be created by repeating the same ambiguous observation. If the system cannot establish a connection between a fresh observation and the particular assignment, it must not silently fill in the gap.

### The operator experience

The intended dashboard is anchored in a prioritized list of exceptions, not in a wall of raw live video. Imagine the operator opening a screen and seeing three synthetic assignments. One has a supported completion receipt; another is still running and is therefore collapsed; the third has an explicit request for human review. The dashboard knows the endpoint, the assigned executor and a safe summary, but it does not need to retain all the observed content. Where allowed, the operator may deliberately open the live view of the target, then take over. The status on the dashboard should update rather than forcing someone to reconcile duplicate task lists.

This is where the Datadog/Dynatrace analogy becomes useful: the monitor's job is to direct attention to meaningful exceptions. However, a visual state classifier should never advertise internal process health, CPU state, hidden job status or application telemetry merely because the screen looked calm. A native telemetry connector may supplement the design in authorized environments. Where the owner has approved one, it's usually the better source. The baseline experiment leaves it out only to learn what a screen can show by itself. The visual observer's claims remain as narrow as its evidence.

## Research and validation plan

### Hypotheses and the minimum useful experiment

The first question is whether AEO improves the operator's ability to manage several simultaneous assignments on machines that the operator owns and has authorized. The targets get no added software, which is a test condition and not the benefit being measured. The hypothesis is not that the system can replace every human action, work unattended indefinitely, or fully understand arbitrary software. It is that a small set of authorized observations combined with explicit task ownership can reduce unnecessary manual checking, while preserving the human's confidence in the information presented.

The best initial experiment is passive and deliberately limited. Use a personal test setup modeled after the three-device desk described above, or replay synthetic, non-sensitive screen sequences if appropriate compatible hardware is unavailable. Build a small, explicit set of sample tasks with visible states and known outcomes. Compare manual single-target switching against an independent two-target view and against a prototype exception summary. An existing multi-machine console such as kvm-eye is a fair choice for the two-target view. There's no need to move actual models, install services on the target machines, touch employer-managed hardware, or grant external agents new privileges. Synthetic traces can establish whether the status logic is coherent before purchasing or connecting equipment; they cannot establish real device compatibility.

For example, a fixed set of test scenarios can represent visible ongoing work, a known successful completion, a synthetic error dialog, an explicit human decision request, unchanging imagery, a stale frame, a disconnected display source, and an ambiguous task indication. The test's answer key may record the real scenario outcome independently; the observer should not receive the answer key. Evaluate its ability to mark an unknown as unknown, rather than merely reward labels that are easy to predict. Include a negative control where the target displays text claiming that a task is complete but the expected evidence is missing. Include another where an unrelated application is active while work continues. These tests are about truthful state recognition, not about remotely manipulating privileged systems.

Potential measures are the proportion of correctly recognized human-decision transitions, false completion rate, missed meaningful exceptions, duplicate alerts per transition, time from a known visible change to a useful alert, total operator time spent checking, observations or processing cost, and whether the same evidence supports the same disposition across repeated runs. Measure a human switching baseline under comparable tasks. Report raw counts, numerator and denominator, latency distribution and task conditions. Do not set a grand improvement percentage before collecting actual baseline data. Compare only equivalent workloads, and distinguish synthetic results from actual device observations.

The most useful output from the initial prototype may not be a dashboard at all. It might be a stand-alone evidence ledger and several screenshots of the proposed interface showing how a task is assigned, how an uncertain observation remains unknown and how the operator filters meaningful exceptions. That is sufficient to communicate the design to maintainers and other technical readers. A polished mockup must be labeled a mockup. A replay must be labeled a replay. Neither should be presented as actual live multi-device control.

### Stages and stopping conditions

| Stage | Objective | Demonstrable outcome | Stop condition |
| --- | --- | --- | --- |
| A. Research map | Check prior art, ownership and extension points | Current source ledger and gap matrix | Existing solution meets the hypothesis without new development |
| B. Synthetic observer | Exercise classification and exception handling on test sequences | Matched baseline and candidate results; honest unknowns | Observer fails to distinguish state or adds more operator effort |
| C. Personal lab observation | Validate two independently observable targets the operator owns, each with a permission record and no added software | Compatible connection evidence, an enforced read-only mode, no unapproved retention | Hardware incompatible or safe scoped observation unavailable |
| D. Controlled interaction | Consider limited human-approved actions on synthetic tasks | A control grant for each device, separate from observation, and a verified stop that covers input, power, media and capture | Ambiguous targeting or insufficient control boundaries |
| E. Delegation | Investigate approved coordination with a native agent or existing tool | A bounded handoff with verified task receipt and outcome | Sensitive context must cross an unapproved boundary |
| F. Release decision | Review actual risk, interoperability, usefulness, support burden | Owner chooses public design only, prototype, external contribution or no further build | No credible incremental value or unresolved security/ownership issues |

Stage B has been run twice, as described below. The first observer met the stop condition. The rebuilt one didn't on the made-up screens, though operator effort has only been simulated, not measured. Stages C to F have not started.

This is a staged evidence plan, not a delivery promise. The chronological order reduces the chance that expensive hardware or major engineering work is undertaken before testing the central hypothesis. Stage A can be accomplished through research and a well-structured written proposal. Stage B can be run independently of buying anything or installing software on a real target. Later stages require separately approved access and a verified environment, and this document doesn't grant either.

For the first test a human reviewer should be able to reproduce how the baseline and candidate states were assigned, identify why an exception surfaced, and verify that no actual task was declared complete on the basis of ambiguous evidence. A failed check is useful information if it leads to a revised hypothesis and more accurate behavior. A repeated failed approach is not progress. Document the initial conditions, test evidence, errors and alternative methods. When the result is not strong enough, leave the hypothesis unresolved instead of moving to a more exciting but less relevant prototype.

### First result: the synthetic observer failed (December 30, 2026)

The first Stage B test asked whether an observer could look at pictures of a screen, compare them with a task record, and say whether the task was running, finished, stuck or waiting on a person. The observer combined text recognition with fixed rules and used no AI chat model. Every screen was made up. No real computer, capture device or person took part.

The labels, measures and stop condition were written down first, and the observer was locked before it saw the 28 held-back screen sequences. Each sequence was divided into stretches of at least a minute with one right label. A visible problem was a failure, a question for a person or a lost picture that showed on the screen.

| Measure | Result |
| --- | --- |
| Stretches labeled correctly | 74 of 99 |
| Sequences in which it called unfinished work done | 5 of 28 |
| Visible problems it raised as needing a person now | 14 of 21 |
| "Needs a person now" alerts that were false | 11 of 27 |

The plan set three stop conditions, and any one was enough. Two were met outright: the observer called unfinished work done, and it raised fewer than 80% of the visible problems. The third relied on a simulated person, so it isn't reported here. An exact rerun gave the same counts. Most of the mistakes were about ownership, not eyesight: 15 of the 25 wrong stretches credited the task with text that belonged to something else, such as an agent's plan or another job.

This is one simple observer failing, not proof that the idea can't work. It kept hardware on hold, because a better picture wouldn't help an observer that couldn't tell whose text it was reading. The next version had to tie each line on the screen to the window and the job it belongs to, and to pass on screens it had never seen, before Stage C could begin.

The test has limits of its own. It's a small set of sequences written to be hard, so the counts aren't rates to expect in ordinary use. AI sessions wrote both the observer and the screens, and they may share blind spots. Nobody's time was measured, so this result says nothing about how much attention a working version would save. The screens, code and detailed results are not in this repository.

### Second result: a rebuilt observer passed (December 31, 2026)

The rebuilt observer ties each line of text to the window and the job it belongs to before it reads anything into it. It uses two text readers, a small text classifier trained on made-up lines, and fixed rules, with no AI chat model and no general-purpose vision model. The stop conditions stayed the same. Separate AI sessions wrote 38 new sequences without seeing either observer, and the rebuilt one was locked before it saw any of them. The first observer then read the same pictures, unchanged.

| Measure | Rebuilt observer, new screens | First observer, new screens | First observer, December 30 |
| --- | --- | --- | --- |
| Stretches labeled correctly | 121 of 132 | 93 of 132 | 74 of 99 |
| Sequences in which it called unfinished work done | 0 of 38 | 6 of 38 | 5 of 28 |
| Visible problems it raised as needing a person now | 26 of 27 | 19 of 27 | 14 of 21 |
| "Needs a person now" alerts that were false | 4 of 37 | 8 of 33 | 11 of 27 |

The rebuilt observer cleared the first two stop conditions, on all the new screens together and on the 28 hard sequences alone. It cleared the third as well, but that one again relied on a simulated person, so it isn't counted as evidence and its figures aren't reported here. On rougher copies of the same pictures it again called no unfinished work done, but it raised 25 of the 27 visible problems and never showed one of them. An exact rerun gave identical readings.

The pass has conditions attached, and they matter more than the score:

- **It depends on written proof.** Nearly every task record named two exact pieces of evidence, such as a count of finished files. When the observer got only the first piece in a follow-up run, it called unfinished work done in 7 of the 38 sequences.
- **It can drop a question too early.** It raised one question for a person, then took it off the list because somebody had posted in a chat window beside the task.
- **Practice was less tidy.** Before the lock, it called unfinished work done once in 84 fresh practice sequences, and in its last practice round it raised only 10 of 13 visible problems. It was changed after each round.
- **The sample is small, and one kind of AI wrote both sides.** The observers and the screens may share blind spots. With 38 sequences, a clean count can't rule out an occasional false "done".
- **Every screen was made up.** The test says nothing about real capture hardware, real applications or how people behave, and nobody's time was measured.

Stage B no longer blocks Stage C, but it doesn't start it or grant permission for it. Only Stage C can show whether any of this holds on a real screen, on computers whose owners have approved it. The screens, code and detailed results of this test aren't in this repository either.

### Alternatives and recommendation

There are four plausible approaches. Building a new general-purpose agent framework would offer control but duplicate mature systems and increase maintenance. Building custom hardware could improve physical experience later, but the prior-art review establishes that much of the transport problem already has solutions. Extending a candidate agent through available adapter or plugin interfaces focuses work on gaps that matter. A pure conceptual brief and passive mockup deliver the communication and community-dialogue benefits with the least engineering commitment.

The recommendation is the latter two, in sequence. This published design thesis is the first step. The first small observer failed its synthetic test and a rebuilt one passed on new made-up screens, so the next question is whether that holds on a real screen, while the existing open-source abstractions are evaluated. Select Hermes as the first upstream conversation because of the recent machine-support and plugin developments, not because it has been proven to outperform OpenClaw for this use case. Maintain model and agent agnosticism at the architectural level. If later research finds that kvm-eye, Herdr or another existing fleet or KVM project already solves the operator problem, report that result and redirect the project toward evidence, interoperability or contribution instead of reinventing it.

## Open research questions

- What is the smallest permission record that an owner can read, an endpoint can enforce and either side can withdraw?
- kvm-eye already combines several independently observable machines with roles and an input stop. Does it, or any other integration, also provide explicit task ownership and a useful exception queue?
- How can an observer tell which window, job or task a line of on-screen text belongs to? The first synthetic test failed mainly on this. The rebuilt observer did much better, but it still credited a neighboring window's changes to the wrong task.
- Which documented plugin or connector interfaces in Hermes and OpenClaw lend themselves to a scoped, optional observation adapter?
- Which metrics demonstrate saved operator attention rather than mere acceleration of individual UI actions?
- How should policy and task evidence remain distinct across execution environments?

Sources were first reviewed December 28, 2026, and reopened on December 30. Revision 0.4 adds only the second test and corrections, and didn't reopen them. Reopen changing product documentation before relying on it. No hardware test or comprehensive novelty search has been performed.

SHOAL began by bringing intelligence to every screen. This research asks whether that intelligence can coordinate authorized work across screens, and return human attention to the decisions that matter.
