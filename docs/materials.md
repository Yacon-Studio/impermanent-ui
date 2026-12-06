# Materials

This is the specification of the material laws. The reasons are in the [manifesto](../MANIFESTO.md). A behavior is admitted only when its counterpart is named: an ordinary thing a person has seen, and the cause that links the interface to that thing.

The designer chooses a material and declares whether the element is a **place** or a **possession**. A place is worn and walked by everyone (a step, a handle, a shared ground). A possession is attended by one person (a note, a letter, a cloth that is theirs). The environment then acts. Age, erosion, decay, lifespan, regeneration, memory, and entropy are readings of the result. They are not inputs.

A future implementation may expose those readings, on a scale from untouched to mature, for inspection and for presentation. Presentation stops at the accessibility floor of the material. A reading of "late" never produces an unreadable name, an invisible focus, or a dead control.

## Timescales

The speeds are the speeds of the world. A young product has young stone. That stillness is the law, kept.

| Material | First change a returning person can see | Mature state | Main causes |
| --- | --- | --- | --- |
| Stone | A few years of collective passage | Decades: a hollow in the middle | Collective contact |
| Wood | A season of handling | Several years: a dark, smooth grip | Contact, sun, dryness |
| Paper | Weeks in the light | Months: a warm amber ground | Sun, absence |
| Brass and bronze | Days: tarnish in neglect, or a bright spot from hands | Months: a stable map of bright and dark | Contact, air, neglect |
| Ink, carbon | Barely, over decades | Still a letter | Light, very weakly |
| Ink, dye | Weeks in the light | A season: a pale stroke, then the floor | Sun, absence |
| Moss | One mild, damp season of neglect | A few years: a mat on the unused field | Neglect, damp, season |
| Lichen | Years of a quiet surface | Decades: a thin crust | Neglect, time, stone or wood |
| Glass | A day: prints where hands rest | The prints fade in days; the pane remains | Contact, dust, neglect |
| Cloth | Weeks of use, or one summer of sun | Years: softer, paler, still cloth | Contact, sun |

Real time is the time of the product. A demonstration may look at two moments side by side. That looking is an instrument, not a cause, and it writes nothing back: no passages, no visits, no exposure. Whether the instrument is provided at all is [decision 2](open-decisions.md).

## The seven readings

Each material below maps all seven. The meanings are fixed.

- **Age.** Time since the element came into the world. Age leaves a mark only where causes have acted. Stone in a dark, unused room stays crisp.
- **Erosion.** Change from contact. On stone, wood, and cloth it smooths. On brass it polishes. On moss and on grass it clears. It is collective on a place and personal on a possession.
- **Decay.** Change from exposure and neglect: light, air, dust, damp, absence. Where the cause pauses, the decay pauses. On paper, what has already yellowed stays yellow.
- **Lifespan.** The real span from untouched to mature, under ordinary exposure. Reaching it means the mature appearance, and it may open the way for succession. It does not remove the element.
- **Regeneration.** The material's way of coming back, if it has one. It is always the answer to a real cause: rain and time for grass, a hand for brass, a new season for moss. It is never a command to undo.
- **Memory.** How long a cause remains visible after it stops. Stone remembers a generation. A fingerprint on glass remembers a few days.
- **Entropy.** Loss of crispness from a named cause: damp feathers ink, dryness cups a board, wear rounds an edge. It is not a noise laid over the surface for atmosphere. Order required for reading and for use stays.

## Environment

The environment is the set of causes the materials can hear. It has four inputs.

### The sun

The sun is a position, computed for the visitor's place and for the present moment: altitude, azimuth, sunrise, sunset.

- If the person offers a finer location, that place is used.
- Otherwise the place is the representative point of the device's timezone, the civil place whose clock the device already keeps. This is approximate, and it is labeled as approximate.
- The only places used are a location the person has offered, or the timezone the device already keeps.
- If no place can be resolved, the circadian law rests. Elements hold a neutral daytime appearance. A sunset is not invented.

From altitude and azimuth the interface receives a shadow: a direction and a length. Shadows are faint. They are the interval beside the thing, not a lighting effect.

Nyctinasty follows altitude. Forms that have this behavior open as the sun rises, stand open through the day, and close as it sets. They are shut through the night. Above the polar circles the same rule follows the real sun: through the midnight sun the form stays open; through the polar night it stays closed. The change moves like the hour hand. Where reduced motion is requested, there is no travel; the form is simply in the state the altitude implies.

A theme switched at a clock hour is not this input.

### The season

The season is the real season of the visitor's hemisphere, taken from latitude and from the astronomical year (the equinoxes and the solstices).

- Northern and southern hemispheres are opposite, and both are correct.
- Latitude comes from the same place as the sun.
- Without a latitude, the seasonal law rests, as the circadian law rests. A northern year is not assumed.
- The seasonal reading has four phases: growth (spring), fullness (summer), release (autumn), rest (winter).

Winter is rest. Vegetative materials slow and wait. They are not removed, dimmed into a theme, or marked disabled. Summer light is a stronger exposure on paper, ink, and cloth. Winter light is a weaker one. Stone ignores the season except where damp and rest decide whether moss may grow.

### Collective and personal use

A **passage** is one real use: an activation, or the crossing of a ground. Hover, glance, and the idle movement of a pointer are not passages.

- On a place, passages accumulate collectively, across visitors.
- On a possession, passages are the owner's.
- One visitor's share of a stone step is real and, by itself, invisible. That invisibility is correct.
- A place needs a count of passages across visitors. How the count is gathered, and what happens when it cannot be reached, is [decision 1](open-decisions.md).
- A flood of scripted passages must not be able to carry a stone through years of wear in a day. Whatever gathers the count limits the rate. The material's timescale is the other limit: thousands of honest passages still read as the beginning of polish.

The worn region is part of the material's form, as the middle of a step is where feet fall. It is the natural point of contact: the center of a tread, the grip of a handle, the thumb's edge of a control. It is not a shape the designer paints.

### Visit history

Visit history is personal. It records, for each possession, the first encounter, the latest return, and the lengths of absence. It is the cause behind the forgetting curve.

- Absence raises the rate of exposure. The rise is steep over the material's first interval and then levels toward that material's maximum rate.
- Return shelters the element. The rate falls to the cared-for rate. Paper kept back from the window still ages, very slowly, because paper does.
- The visible state is the accumulation of exposure. Return does not bleach what the light has already done.
- The curve modulates decay. It has no term that deletes, disables, or clears the person's content.
- Places do not fade because a person forgot them. A step wears when it is walked and otherwise waits.

## Stone

**Seen in the world.** Thresholds, church steps, the paving in a doorway. The hollow is in the middle. The sides stay square for a long time.

**Causes.** Collective contact. Weather, over spans longer than a product's life, so that within the product stone is almost still. Neglect invites moss and lichen. It does not rot the stone.

**Timescale.** Years before a returning person can see the polish. Decades before the hollow is plain. Centuries for wear as deep as an old city. Inside a young product, stone looks new.

**Readings.**

- *Age.* Long, and nearly silent until passages accumulate.
- *Erosion.* Collective. The center smooths and lightens slightly. Edges stay. Wear finishes the stone; it does not chip it.
- *Decay.* None from time alone.
- *Lifespan.* Open. Stone outlasts the people who use it. Maturity is the hollow, and the element continues.
- *Regeneration.* None. A smoothed step stays smooth. New stone may be set beside it, and that join is a scar, not a healing.
- *Memory.* Very long. The shape of use remains for generations.
- *Entropy.* Low. Detail simplifies in the worn region. The form stays whole.

**Early.** Crisp edges, even grain, the center like the sides.
**Mid.** A pale, smoother path in the center. The periphery is unchanged.
**Late.** A shallow bowl of use, soft to the eye, still entire, still a step.

**Regeneration.** It does not regenerate. Clearing moss off it is contact, and it reveals the stone that was already there. It does not restore an arris that feet have rounded.

**Accessibility floor.** Inscriptions and labels sit outside the bowl, or in a cut that wear does not reach, and keep AA contrast against the stone. Focus is a kerf the wear does not erase. The hit target remains the whole step. Moss may not colonize the name, the focus, or the target.

## Wood

**Seen in the world.** A handrail, a floor, the arm of a chair, a shrine floor darkened by bare feet, a spoon. The touched place darkens and goes smooth.

**Causes.** Contact, which leaves oils and abrasion. Sun on an exposed face. Dryness and damp, which move the grain and the joints. Indoor winter dryness is a real dryness.

**Timescale.** A season of daily handling darkens a grip. Years deepen it. Decades cup a floor.

**Readings.**

- *Age.* Visible as color and as raised grain, and only where light, hands, or dry air have been.
- *Erosion.* The grip thins in finish, darkens, and smooths. The law stops at a smooth, sound rail. Splintering and breakage are outside it.
- *Decay.* Sun ambers or silvers the exposed face. Damp in neglect raises the grain and dulls the finish. Dry neglect is quiet.
- *Lifespan.* Years to decades. The mature rail is still a rail.
- *Regeneration.* Care in the ordinary sense: handling and a little oil keep the surface supple. This slows dullness. It does not lift a dent.
- *Memory.* High for hands, moderate for light.
- *Entropy.* Low. Joints may open a little. The rail's line stays.

**Early.** Even color, a raw smoothness.
**Mid.** A darker grip, a few honest dents, the unheld parts still fresh.
**Late.** Deep color where hands go, honey or silver where the sun stayed, the form intact.

**Regeneration.** Limited to the surface film. A cut, a dent, and a deep darkening remain. Wood does not forget a blow.

**Accessibility floor.** Darkening must not carry text below AA. Text on wood sits on a reserved, unworn field, or the ink is chosen for the darkest state the wood can reach. Focus is a kerf, visible on both raw and darkened wood. The grip does not shrink.

## Paper

**Seen in the world.** A letter in a window, a paperback, a note on a desk. Light warms the sheet. Hands soften the corner. The words stay.

**Causes.** Sun and strong daylight, as a dose. Handling, at the edges. Damp, which cockles the sheet. Absence, which leaves it in the light. Return, which shelters it. The forgetting curve is this material's clock: the curve changes the rate, and the light does the work.

**Timescale.** Weeks in a window for a visible warmth. Months for an amber sheet. Years in a drawer for a mild tone. The cared-for rate is the drawer. The neglected rate is the window.

**Readings.**

- *Age.* Visible only as accumulated exposure.
- *Erosion.* Handling rounds a corner and slightly soils the thumb's place. It does not thin the text.
- *Decay.* Light warms the ground, from cool white toward amber. The change is one way.
- *Lifespan.* Months under neglect, years under care. Maturity is a fully warm sheet that still holds its text. The sheet is not removed at the end of the span.
- *Regeneration.* None for color. Shelter only slows what comes next.
- *Memory.* The sheet remembers the light it has received. It does not offer that memory as something to rewind.
- *Entropy.* A slight wave from damp. The block of text stays aligned. Cockling stops before it disturbs reading.

**Early.** Cool ground, sharp corners.
**Mid.** Warm ground, a soft thumb-edge, text unchanged.
**Late.** Deep cream or light amber, round corners, text still at the floor.

**Regeneration.** Paper does not un-yellow. Returning a note to the drawer is shelter, not restoration.

**Accessibility floor.** The ground's lightness is clamped so that the ink on it keeps AA contrast. Yellowing stops at that clamp. Essential text on paper is carbon ink, specified below. Focus remains a clear line on the warmest ground the sheet is allowed to reach. The words are the content: they are present, selectable, and stored, whatever the color of the sheet.

## Brass and bronze

**Seen in the world.** The bronze foot of St. Peter, polished on the toes and dark in the recesses. Door handles, a rail, the bright oval on a latch where the thumb always lands.

**Causes.** Contact, which removes oxide and leaves a soft mirror. Air and neglect, which return the oxide. Damp speeds the darkening. The sun mostly reveals the contrast; it is not the main cause.

**Timescale.** Days for a first tarnish on a neglected handle. Days of real use to brighten the place of the thumb. Months for a deep, stable brown in the unheld parts. This is fast enough to see across ordinary life, which is why the metal teaches the law more quickly than stone.

**Readings.**

- *Age.* The map of bright and dark.
- *Erosion.* Touch polishes. The loved place shines. This is a finishing, not a loss.
- *Decay.* Neglect darkens, evenly at first. The dark is rest, not damage.
- *Lifespan.* Open. The surface cycles between polish and tarnish for as long as the object exists.
- *Regeneration.* Touch regenerates brightness, locally, at the point of contact. When the hand stops, brightness recedes again, over days and weeks.
- *Memory.* Short for a given shine. Long for the place of shine: the bright region returns where hands return.
- *Entropy.* Low. Tarnish is even until use differentiates it. It does not become speckled noise.

**Early.** An even, quiet metal.
**Mid.** A bright oval in a darkening field, or a bright face and a dark back.
**Late.** Deep brown where no one reaches, a soft mirror where the hand always is.

**Regeneration.** Brightness returns under the hand and fades without it. The metal does not accumulate a hollow on the timescale of a product; polish is the whole of its wear. (The toes of an ancient statue are the work of centuries of a crowd. A product may show the beginning of that smoothness, not the vanished toe.)

**Accessibility floor.** Meaning is never carried by shine alone. Labels sit off the mirror, in a tone that holds on both bright metal and brown oxide, at AA. Focus is a dark line visible on both. Glare does not erase the name. The control is operable when it is brown and when it is bright.

## Ink

**Seen in the world.** A manuscript line, a signature, iron-gall ink that has gone brown, a shop ticket faded in a window, a carbon line that has not faded at all.

Ink has two grades. The designer names the grade. If the ink is a name, a value, an instruction, or the only affordance, it is carbon. Dye is for marks that are ambient and repeated elsewhere in a durable form.

**Causes.** Light. Damp, which feathers a line while it is fresh and softens its edge later. Absence, for dye, through the same forgetting curve as paper. Contact smudges dye only while it is fresh, a short early interval. After that, hands do not wear a mark the way they wear stone.

**Timescale.** Dye: weeks in the window, a season to its floor. Carbon: decades, and still a letter. Iron-gall browns and thins and then holds.

**Readings.**

- *Age.* Loss of density in dye; almost none in carbon.
- *Erosion.* Negligible after the ink has dried.
- *Decay.* Light. Dye approaches its floor and stops. Carbon barely moves.
- *Lifespan.* The grade is the lifespan. Maturity for dye is the palest stroke the floor allows. The stroke remains a stroke.
- *Regeneration.* None. A faded mark stays faded. Writing again is a new mark. If the old one is still there, the pair is a palimpsest: a scar.
- *Memory.* The mark is a memory. Fading makes it lighter. The stored words remain.
- *Entropy.* Damp can feather an edge. Letterforms stay legible. Feathering is capped well before characters blur into each other.

**Early.** Dense and sharp.
**Mid.** Dye has warmed and thinned slightly. Carbon looks as it did.
**Late.** Dye is a gray-brown ghost, still a character, at the floor. Carbon is still dark.

**Regeneration.** Ink does not return. Shelter slows dye. It does not replenish it.

**Accessibility floor.** Carbon used for any essential text stays at or above AA against the worst ground it can sit on, including late paper. Dye may approach a lower visual weight only when the same content exists in carbon, or in the stored text, and the dye is not the accessible name. Focus never depends on dye. If there is doubt about a mark's duty, the ink is carbon.

## Moss and lichen

**Seen in the world.** Moss in the joints of a north wall, a mat on a stone that no one walks, lichen as a slow crust on a gravestone. Sweep a path, and the stone is bare again. Leave it, and the green returns.

**Causes.** Neglect, shade, and damp. The season: growth in mild wet months, rest in winter and in drought. Contact and care remove it. Traffic is the enemy of moss, which is the inverse of stone's erosion.

**Timescale.** Moss: a film in one favorable season, a mat in a few years of continued quiet. Lichen: years to appear, decades to matter. Lichen is for places that are truly left alone. A product that is young shows lichen only as a beginning, or not at all.

**Readings.**

- *Age.* Coverage and thickness, conditional on damp and season.
- *Erosion.* Traffic and touch clear it. The clearing is the record of use.
- *Decay.* The moss itself does not decay on a timer. Drought browns it. Winter rests it. Deep neglect of the host is what allowed it to exist.
- *Lifespan.* Conditional. It is present while the conditions hold, and dormant when they do not.
- *Regeneration.* Strong, and not instant. Clear it, and if neglect, damp, and season return, it returns over the same timescale it used before. Winter dulls it; spring continues it. The person is not given a control that summons or dismisses it.
- *Memory.* It remembers the shape of what was left alone. A bare path through a mat is the memory of feet.
- *Entropy.* The edge is soft, because growth is soft. The softness stays in the margin.

**Early.** A green shadow in the joints.
**Mid.** A mat on the unswept field. The walked places are bare.
**Late.** A continuous cover on what was abandoned, with the used places still reading as stone, wood, or path.

**Regeneration.** As above. Regrowth is a season-scale event. Browning in drought and dormancy in winter are rest, followed by return when the conditions return.

**Accessibility floor.** Moss and lichen occupy joints, margins, and unused surface. They stop before a label, a focus indicator, or a hit target. They do not reduce the contrast of anything that is read or operated. They receive no pointer and no keyboard. If the only remaining surface would be covered, they do not grow.

## Glass

**Seen in the world.** A window, a vitrine, a lens. Fingerprints where hands rest. Dust if no one is around. Sea glass, smoothed by years of water, is the long form of the same family; an interface does not pretend to have had that ocean.

**Causes.** Contact, briefly: oils and prints. Neglect: a fine dust. Air and ordinary days: the prints thin out. Damp can fog the pane and then clear. Light is a weak cause on any timescale a product will see.

**Timescale.** Prints within a day of contact. Dust within a week of neglect. Prints and dust decline over days of ordinary air and light. True aging of the pane is out of scope.

**Readings.**

- *Age.* Within a product, the history of prints and dust, not a yellowing of the glass.
- *Erosion.* Prints at the natural touch points. They are traces. They are not damage, and they are not kept forever.
- *Decay.* Dust dims luminosity slightly under neglect.
- *Lifespan.* The pane does not have a death. Its short cycle is the whole life of its surface.
- *Regeneration.* Prints and dust clear with time, faster in light and air, slower in a closed case. There is no control that wipes the glass in order to deny that hands were there.
- *Memory.* Short. Glass is honest about forgetting.
- *Entropy.* Low. Haze, when it exists, is even and capped. Prints stay local.

**Early.** Clear.
**Mid.** A few prints at the touch points, or a faint bloom at the edge if neglected.
**Late.** Still a window. What stands behind it remains fully usable and readable. The frame may show more life than the pane.

**Regeneration.** The surface clears itself over days. It will mark again at the next real contact. Nothing is stored in order to reprint an old fingerprint for effect.

**Accessibility floor.** Text is not placed under a print. Haze does not cover glyphs, and its cap keeps anything read through the glass at AA. Focus sits on the frame or in front of the pane, and does not depend on the glass being clear. Content behind the glass is data: dust does not obscure it past the floor, and does not replace it.

## Cloth

**Seen in the world.** A cuff, a cushion that holds the shape of a body, indigo paler at the fold, a curtain faded on the south side, a temple cushion worn light in the center.

**Causes.** Contact, which lays the nap and shines the rubbed place. Sun, which fades the dye. Season, through the strength of that sun. Neglect, which lets a crease set and a little dust settle. Damp, which softens fibers and can ease a shallow fold.

**Timescale.** Weeks of daily use to shine a cuff. One summer to fade a curtain's face. Years to bring a cushion to its mature softness.

**Readings.**

- *Age.* Fading and the cloth's knowledge of the body, both caused.
- *Erosion.* The loved place becomes smoother, a little lighter, softer. The law stops while it is still cloth. Holes and unraveling are outside it.
- *Decay.* Sun fades dye. A neglected crease sets. Dust dulls the surface.
- *Lifespan.* Years. Maturity is a quieter color and a smooth center. The cloth remains itself.
- *Regeneration.* Dust eases with ordinary handling and time. Dye does not return. A shallow crease may ease with damp and use. A deep fold can remain as a scar.
- *Memory.* High for the place of the body. Moderate for color.
- *Entropy.* The weave stays. Edges do not unravel under this law.

**Early.** Even dye, an upright nap.
**Mid.** A softer center, a paler face toward the window.
**Late.** The color quieter, the touch-place smooth, the shape still the shape.

**Regeneration.** Partial and slow, and only for dust and for shallow folds. Color and deep creases stay.

**Accessibility floor.** Dye is never the sole carrier of a state. Where color distinguishes, a second channel exists: form, position, or a written label. A label printed on cloth follows the paper and ink floors, including at the palest the dye may go. Focus is not a shift in the dye.

## How materials meet

A material may host another when three things are true.

1. The host's neglect, or its exposure, has passed the guest's threshold.
2. The season and the climate allow the guest.
3. The guest yields to the host's names, focus, and targets, as moss yields to an inscription.

Climate, when it is not measured, is a named stand-in taken from latitude: equatorial, subtropical, temperate, subpolar, polar. It modulates damp for moss, cockling for paper, and movement for wood. It is not presented as a hygrometer. Interaction counts are never used as a substitute for damp.

Admitted meetings:

- **Moss on neglected stone.** Where collective passage is low, and damp and season allow, moss colonizes the margins and then the unused field. High passage keeps the center bare and smooth. The stone and the moss are both visible through the middle of this. Lichen follows the same pattern more slowly, and prefers stone that has been quiet for longer.
- **Moss on shaded, neglected wood.** The same law, on a rail no one holds or a sill that stays damp. A handled grip stays bare.
- **Ink on paper.** The sheet yellows with light. Carbon on it holds. Dye on it fades with the same light and stops at its own floor, above the point where the character fails. The paper's clamp and the ink's clamp both apply.
- **Brass in wood.** A wooden rail darkens in the hand while a brass fitting on it brightens in the same hand. One cause, two materials.
- **Brass in a break.** The rare scar: a join filled with metal, as in kintsugi. It is chosen explicitly. The default scar, below, has no gilding.
- **Cloth over wood.** The covered face of the wood stays raw, because the sun never reached it. If the cloth is later removed, the boundary between raw and colored wood is a scar of the covering.
- **Glass in front of paper.** The pane remembers the week, in prints. The sheet remembers the months, in warmth. Each keeps its own memory. Prints do not land on the text.

Refused meetings: lichen on glass, moss over a label, any guest that reduces a floor, any guest summoned by the designer as decoration rather than by neglect.

## Scars

A scar is recorded when the structure changes: a replacement, a mending, a covering removed, a form that has yielded under succession.

The previous outline remains, as on a walled-up window. It is a difference of surface, a seam, a slight change of plane. It is visible, and it stays quieter than the current form. It does not lower the contrast of the new form's content, and it does not take the place of a label.

The default scar is the trace in the wall. Brass in the join is the exception described above.

A scar does not weaken function. The mended place is the sound place. Nothing in the scar's presentation removes the previous record: if the old form held information, that information still has a home, either in the scar's retained name or in the store the ethical rule already requires.

Scars are not cleared by time, and they are not cleared by a command.

## Sedimentation

Sediment is the memory of passages across a ground.

- On a shared ground, the path is collective, like a desire line in grass.
- On a possession, it is personal, like a book that opens at one person's pages.
- Passage, as defined above, is the only deposit. The pointer, moving and clicking nothing, leaves no trace.
- Recovery is a material law. Grass and moss return on ground that is no longer crossed, at the speed of those materials and in the fitting season. Snow, if it is ever used as an image, may only be real winter in a climate that has snow, and it fills between falls; it is not a permanent texture.
- The designer provides the ground and the recovery. The designer does not draw the path.
- A recovered path may leave a slight scar of its old line, fainter than the walked one, and then that too quiets if the ground stays unused.

## Succession

Succession begins when a place has reached a material condition that makes a new form possible: a stone long neglected, a structure whose season of use has ended, a clearing where something was removed by an explicit act.

The new form is born from that condition. It coexists with the old. Moss with stone is the small case. The fig in the ruined room is the large case: both are present, and over a long time the new form becomes the place.

The timing is the guest's own timescale, modulated by season. It is not a release schedule.

During coexistence the old form remains operable and readable. When the old form finally yields, the yield is explicit in the design of that succession, the scar of the old outline remains, and the information has already been given a home. Succession is not a way to let data fall out of the interface by growing over it.

## Irreproducibility

Some configurations are functions of the real moment and of visit history: the light and the shadow, the particular brightness of a handle today, the phase of a flower, the exact softness of a path that is in the middle of growing back.

- These configurations are computed from causes. They are not stored as a snapshot in order to be restored.
- A reload is a new moment. If the causes are unchanged, the appearance is unchanged. If the sun has moved, it has moved. The system does not freeze a favorite hour.
- Visit history changes the forgetting curve and the personal paths. It is not a seed the designer scrubs.
- What is singular is the arrangement. The person's content is stored ordinarily, and it survives every change of light, season, and wear.
- A sweeping-away, in the sense of a sand mandala, exists only as an explicit designed act, of the same family as succession, with the ethical rule applied first. It is never the default end of a visit.

There is no operation whose purpose is to reconstruct a past configuration.

## Presentation floors, in one place

These hold for every material, at every reading.

- Ordinary text: contrast of at least 4.5 to 1 (WCAG 2.2 AA). Large text: at least 3 to 1.
- Focus: visible at 3 to 1 or better against the adjacent colors, on the brightest metal and on the darkest wood the material allows.
- The accessible name, the role, and the value do not fade, yellow, tarnish, or grow over.
- Hit targets do not shrink. Elements are not disabled, removed, or made inert by age, wear, neglect, night, or winter.
- Vegetative growth never covers a control.
- Reduced motion: no animated passage from one state to another. The state implied by the world is the state shown.
- Stored content and stored function are independent of every reading above. The readings affect the surface.

A custom material, if the library later allows one, is held to this section and to the counterpart rule in [decision 3](open-decisions.md).
