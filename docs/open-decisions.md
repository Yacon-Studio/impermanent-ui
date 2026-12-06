# Open decisions

Three choices are still open. Each one changes the shape of any future system. The [manifesto](../MANIFESTO.md) and the [materials](materials.md) are written so that a decision can be revised without rewriting the laws.

For each choice: the options, the trade-offs, and a recommendation.

## 1. Collective erosion, or personal erosion

A stone step is hollowed by everyone who climbs it. The manifesto takes that as the law for shared things: erosion of a place is collective. Mortality of a possession follows one person's returns and absences. The open question is how a system should gather the crowd, and what it should do when the crowd is out of reach.

### Options

**Personal only.**
Wear lives on the device. Each visitor has a private stone. Nothing is shared. A passage is this person's passage.

**Collective only.**
Every place reads a shared count of passages. The system requires a small shared backend. If the backend cannot be reached, the place does not invent a local wear and does not update.

**A pluggable source, with a local fallback.**
The system speaks to an adapter. A shared adapter contributes anonymous passages from all visitors. With no adapter, or when the adapter cannot be reached, the place uses a ledger on the device. The element makes it plain which cause is operating: the crowd, or this hand alone.

### Trade-offs

Personal wear is private, simple, and available offline. It also makes a fiction out of the step and the statue. One person's passages, on a true stone timescale, leave nothing the eye can see. Either the stone looks eternal, which is honest and easy to read as a mistake, or someone speeds it up, which breaks the timescale. Personal history remains the right cause for paper, dye, and the forgetting curve. It is the wrong sole cause for a threshold.

Collective wear is the counterpart of the real step. It needs storage, a definition of a passage (already given in the materials: one real use), and a limit so that one client cannot carry a stone through years of wear in an afternoon. It needs a privacy boundary: counts of passages, with no identity and no profile of a hand. It fails closed when the network fails. A library that cannot render without an account is a heavy thing, and a design study will often be opened alone.

The fallback keeps the study usable and keeps a product workable offline. Its risk is a quiet lie. If local wear is drawn as though it were the city's wear, the cause has been falsified. The fallback is only acceptable if the smaller cause is visible in the model and, where the designer shows a source at all, nameable. Two ledgers must not be added together after the fact without care: a burst of local passages, later joined to the crowd, would double-count the person who was offline.

Sedimentation on a shared ground has the same choice, for the same reason. A desire path is made by a crowd.

### Recommendation

Use a pluggable adapter, and keep a local fallback.

Collective erosion is the law for places: stone, bronze that is truly public, shared grounds. Personal history is the law for possessions: the note, the letter, the cloth that is one person's. The two causes stay separate. The adapter is the collective source. When it is absent or unreachable, the place shows personal wear, at the personal scale, and records that the cause is this hand. It does not present that wear as the crowd's. When the adapter returns, the crowd's count is the one displayed for the place; the local interval is reconciled so the person's passages are not counted twice.

The adapter stores anonymous passage counts, rate-limited, and nothing that identifies a person.

## 2. Real time, or compressed time

Stone changes over years. Brass changes over days. A person reviewing the work may want to see a late state before the years have passed. The open question is whether compressed time is part of the product or only a way of looking.

### Options

**Compressed time as a product control.**
A person, or the designer, can accelerate, scrub the hour, or scrub the season. The same control ships with the interface.

**Real time only, including in demonstrations.**
The product and the demos both move when the world moves. Early and late states are shown, if at all, as recorded stills: two photographs of one door.

**Real time in the product, and an observation mode for demonstrations.**
The product has no speed and no scrub. A demonstration may look at a hypothetical instant — a stated hour, a stated season, a stated age of passages — in order to see early, mid, and late side by side. The mode is labeled as an instrument. It is not a cause.

### Trade-offs

A control in the product makes the laws visible in a sitting, and it teaches the wrong lesson. The cause of a change becomes the slider. That has no counterpart in the world. It also invites spectacle, which the temperament refuses. Once the control exists, it will be used to make things perform.

Real time everywhere is coherent. It is also mute in a review. A reader of the demo cannot watch a threshold become smooth, because the threshold should not become smooth while they watch. Stills tell the truth and cannot show coexistence, recovery of a path, or a flower closing over a real dusk. They are honest and thin.

An observation mode lets the study be discussed with our eyes open. It can leak. If the mode is a convenient parameter of the material system, every product will switch it on. If a session spent in the mode writes passages, exposure, or visits, a few minutes of looking will scar the real history. The mode has to be sterile.

### Recommendation

Keep real time in the product. Allow compressed time only as an observation mode in demonstrations.

The mode is not a property of a material and not a control in the product. A demonstration harness may evaluate the laws at a hypothetical instant and show the result. That evaluation does not write collective passages, personal visits, exposure, or scars. Leaving the mode returns the view to the real sun and the real history, unchanged by the looking.

The hour hand remains the speed of the product. A change you can watch happening has not been correctly scaled.

## 3. Materials as the core of the system

The manifesto says the designer chooses materials, and that the seven readings are consequences. A future library still needs a shape. The open question is whether that shape is the material, or the readings turned into controls.

### Options

**The seven readings as the public controls.**
An element takes numbers or durations: an erosion rate, a lifespan, a decay. Materials, if they exist, are presets that fill those numbers in.

**A closed list of materials.**
The designer names stone, paper, brass, and the others in the specification. The readings are internal. A material the list does not contain cannot be added without changing the system.

**Materials as the public language, readings as the way a new material is declared.**
The common act is to choose a material from the specification and bind it to a place or a possession. The seven readings remain available for the declaration of a custom material. They are not the controls on an ordinary element.

### Trade-offs

Public readings are flexible and familiar, and they are the path back to animation. A lifespan of seven days, with no named cause, is a timer. Presets do not prevent the numbers from being edited afterward. The counterpart rule would sit in documentation, where it is easy to skip.

A closed list is clear. It matches the specification as written. It will be too small. Lacquer, leather, plaster, salt, and bone all have counterparts, and someone will have a true reason to use one. A closed list forces a fork, or a dishonest mapping onto "wood" or "stone."

An open declaration keeps the common path inside the philosophy and leaves a door for materials that still obey it. The risk is the door. If a custom material may use any function at all, the readings become animation by another name. The declaration has to be narrower than a general scripting surface: a finite set of causes, real timescales, the floors, and a named counterpart.

### Recommendation

Yes. Materials are the core.

The public act is to choose a material and to say whether the element is a place or a possession. The shipping materials are the vocabulary in [docs/materials.md](materials.md). The seven readings stay available for custom materials, and only for that.

A custom material is admitted when all of the following are true.

- Its counterpart is named: the ordinary object, and the cause a person has seen acting on it.
- It listens only to causes the environment already has: contact, sun, season, neglect, return, damp and dryness, collective passage, personal visit history.
- Its timescales are real units: days, seasons, years. It does not take an easing curve, and it does not take a duration whose only job is to finish while someone watches.
- It defines early, mid, and late appearances, and a regeneration that is either absent or tied to a cause.
- It keeps the presentation floors in the materials specification, at every reading.
- It states which meetings with other materials are admitted, under the same three conditions as any guest.

An ordinary element does not accept an erosion rate, a decay rate, or a lifespan. If a mature state needs to be art-directed on its own, the material is the wrong material.
