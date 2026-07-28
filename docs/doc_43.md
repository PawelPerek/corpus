# Design-Review Transcript: The Astra RAM-Size Debate (2 MB vs. 4 MB, 1990)

**Halcyon Entertainment Systems — Astra Program (Codename: Vega)**
**Design Review DR-14 — Launch BOM Freeze, Main-Memory Populate Decision**
**Manifest #43 — G4 — design-review debate transcript**

**Date:** Wednesday, 16 May 1990, 0900–1108 EDT
**Location:** Kingfisher Room, Building 2, HMS Nashua HQ (video link to the Hudson bench)
**Classification:** Internal — Engineering. Retained per "the errata sheet is the product."
**Recording secretary:** J. Ferro (verbatim to the extent legible; interruptions marked with —)

**Attendees**
- **Warren Ashby (WA)** — Astra Program Director; chair
- **Dr. Elaine Vosburgh (EV)** — System Architecture (founder)
- **R. T. "Cass" Castellano (CC)** — Systems & Firmware (founder); Sunrise lead
- **Dale Furlong (DF)** — Cost & Manufacturing Engineering
- **Ted Kowalczyk (TK)** — Component Procurement (DRAM/ROM contracts)
- **Priya Sundaram (PS)** — First-Party Engine Group / Developer Relations
- **Miguel Reyes (MR)** — Memory Controller / HBI/1 design (reports EV)

**Pre-read circulated 11 May:** draft *Astra Memory Map & MMIO Register Reference* (rev 0.3); Furlong's BOM-freeze exhibit DR-14-A; Kowalczyk's DRAM contract letter file; Sundaram's "Working-Set Budget for a 60 Hz Title" memo.

---

**[0902] WA:** We freeze the launch BOM on the 30th, so this is the last review where main-memory population is still open. The architecture is not on the table — Elaine's map is signed. The question is exactly one number: do we populate two megabytes or four. Everything else in this room is argument in service of that number. Dale has the cost exhibit, Priya has the developer case, Ted owns the DRAM curve. Elaine, set the frame first so we're not confusing populate with architecture.

**[0903] EV:** Right, and I want that distinction on the record because it keeps recurring. The Astra physical map reserves the entire window from `0x0000_0000` up to the Talon cartridge base at `0x0800_0000` for main DRAM. That is a hundred and twenty-eight megabytes of address space. We are not architecture-limited at two, or four, or thirty-two. HBI/1 decodes the low window the same regardless. So nobody in this room gets to say "we can't grow later" — the *map* grows. What we're deciding is how many DRAM die we solder down for the 1991 launch board, and what that costs, and whether the launch title set can live inside it.

**[0904] WA:** And the map's low window is frozen either way?

**[0905] EV:** Frozen. RAM at `0x0000_0000`. MMIO at `0x1E00_0000` — GPU, Sanderling, pad registers. The nest-RAM alias sits at `0x1F00_0000`, boot ROM at `0x1FC0_0000`. Those four bases do not move for the life of the platform. Whatever we populate has to be a prefix of that RAM window starting at zero. Two megs is `0x0000_0000` to `0x001F_FFFF`. Four is to `0x003F_FFFF`. Both are legal; both leave the cart, MMIO, nest, and ROM decodes exactly where the SDK will document them.

**[0906] CC:** Which is the part that actually matters downstream, so let me say it now and then shut up: whatever number we pick becomes a *contract*. Every Talon title mastered against Astra will assume it is true. If we ship two and a developer writes to `0x0028_0000` because their dev unit happened to have four, that title is broken on every retail box. So this is not a "populate more if we can afford it" decision. It's a floor that everyone builds on top of forever. Pick the floor you can guarantee at volume, not the ceiling you wish you had.

**[0907] PS:** Cass, that cuts the other way just as hard. If the floor is two, then two is what launch games target, and we're stuck at two for the *whole generation* even after DRAM gets cheap, because raising it breaks the same contract in reverse.

**[0908] CC:** Correct. Which is exactly why I want the floor set with eyes open. Go on, Dale.

**[0908] DF:** Exhibit A. The launch board target is a hundred and eighty dollars COGS for a two-ninety-nine retail — that's the number Warren's been given by the division, and it already assumes the Larke die comes in on the point-seven-five-micron yield curve at roughly forty dollars, KF1 at twenty-two, Sanderling at nine, the Sunrise ROM mask, the HPort silicon, the case, the shielding, one Merlin pad, and the power supply. Main memory in that build is budgeted at **eighty-eight dollars** for two megabytes. That single line is already the largest single-component cost on the board — larger than the CPU.

**[0909] WA:** Break the eighty-eight down.

**[0910] DF:** Two topologies, and this is where four megs gets ugly. Topology one is sixteen one-megabit fast-page parts — 256K-by-4 organization, eighty-nanosecond — at five-fifty each in our contract volume. That's eighty-eight in silicon but sixteen placements, sixteen sets of pads, refresh fan-out across the whole array, and it eats board area we do not have next to the HBI/1 stub traces. Topology two is four *four*-megabit parts, one-meg-by-four, which gives the same two megabytes in four placements on a sixteen-bit-wide bank. Cleaner board, half the refresh headache. But four-megabit die today runs — Ted, correct me —

**[0911] TK:** Thirty-eight dollars a part, contract, this quarter. Four of them is a hundred and fifty-two. So the "clean" two-meg build is nearly double the "ugly" two-meg build purely because four-megabit is a premium part right now.

**[0912] DF:** So at *two* megabytes we take the ugly sixteen-chip one-megabit build at eighty-eight and live with the placement pain. Fine. But *four* megabytes is where topology one dies — thirty-two one-megabit parts is not a console, it's a memory board, we physically can't place it. Four megs forces you onto four-megabit die: eight of them, at thirty-eight, is **three hundred and four dollars.** Even on Ted's optimistic 1991 contract that's —

**[0913] TK:** — two-twenty to two-forty at launch volume. Call it two-thirty for eight parts.

**[0914] DF:** Two-thirty. So going from two megs to four megs adds roughly a hundred and forty dollars to a hundred-and-eighty-dollar COGS target. That's not a trim. That's a different product. Four-megabyte Astra is a four-hundred-dollar console minimum, or it's a two-ninety-nine console sold at a fifty-dollar loss per unit at launch, times launch volume, and I don't have to do that arithmetic for anyone.

**[0915] PS:** Can I —

**[0915] WA:** Let Ted finish the curve first, then you get the floor, Priya. Ted, the four-megabit price — where's it going and how fast, and how much do you trust it?

**[0916] TK:** Four-megabit is on the steep part of the descent. It crossed into volume production last year; every fab in Japan and Korea is tooling it. My contract letters model roughly thirty-five to forty percent per year decline. So: thirty-eight now, projected twenty-two to twenty-six by the 1991 launch quarter if we sign volume now, and low-to-mid teens — call it fourteen — by 1993. *But.* And this is the part I put in the letter file in bold. We got burned in the '88 shortage. When demand spikes and a fab has a bad quarter, that curve doesn't just flatten, it *reverses* for two and three quarters at a stretch. I will not underwrite a BOM that only closes if four-megabit hits twenty-two on schedule. If we bet the launch price on the curve and the curve stalls, we ship at a loss into our own launch. Two megs on one-megabit parts, by contrast, is boring, deep, second-sourced, and the price only goes down. I can sign that contract today and sleep.

**[0917] EV:** Note for the record that Ted's fourteen-dollar 1993 number is real and it comes back to bite us. By the Astra Slim board in '93 we could afford four-megabit trivially. But by then the two-meg floor is a shipped contract with a library on top of it, so we *can't* raise it. The window to choose four is now or never, and "now" is when four is most expensive. That's the trap in this whole class of decision.

**[0918] WA:** Understood, and noted. Priya — the floor. Make the case that two isn't enough.

**[0919] PS:** Thank you. My memo is the working-set budget for a real 60-hertz title, and I want to walk the subtraction because "two megabytes" sounds enormous until you spend it. Start with two. Cass's Sunrise runtime wants resident space in RAM even though the ROM's separate — stacks, the HABI-1 syscall tables, the interrupt frames, the pad-poll buffers. Cass, that's —

**[0920] CC:** Ninety-six kilobytes reserved for the system, conservatively. I can defend that number in *Astra Developer SDK & Programming Guide* when it ships; it's mostly stacks and the trap tables.

**[0921] PS:** Ninety-six K gone. Now the framebuffer, and here's the thing people forget about Astra — KF1 has *no VRAM.* It's unified memory. It draws into main RAM. So the framebuffer is a bite out of my working set, not out of some separate graphics pool. At 320-by-240, eight bits per pixel out of the 4096-color palette, that's seventy-five kilobytes a buffer. Double-buffer to not tear at 60 hertz and that's a hundred and fifty K. Gone. Now Sanderling — the DSP has a two-K sample cache on-die, but the wavetable and the ADPCM banks it DMAs from live in main RAM, and eight voices of decent instruments is not small. Budget a hundred and twenty-eight K for staged audio. Gone. Display lists and the GX MAC scratch buffers for the affine-quad setup, another sixty-four K. Gone. Add it up: I've spent about four hundred and forty kilobytes before a single tile of *game* is resident. Out of two megs that leaves me roughly one-point-five-five megabytes for everything the player actually sees and touches — decompressed tiles, sprite sheets, the level's collision and script data, the enemy tables. On a scrolling action title that is *tight.* On anything with a big streaming world it's a straitjacket.

**[0922] MR:** Priya, quick correction on the framebuffer — you can't just double-buffer for free on this bus.

**[0923] PS:** Go ahead.

**[0924] MR:** HBI/1 is sixteen bits at thirty-three megahertz. Sixty-six megabytes a second, *peak*, and that peak is shared three ways — Larke fetching, KF1 filling, Sanderling DMA'ing — because it's all one bus into one memory. At sixty frames a second your entire bus budget is about one-point-one megabytes *per frame* for all three masters combined. Your double-buffer costs you a read-modify-write pass over a hundred and fifty K of framebuffer every frame just to composite, before KF1 lays down a single new pixel. So my point is —

**[0925] CC:** — his point is the one I was going to make, so let me sharpen it into a knife. **More RAM you can't feed doesn't help you.** The bus is sixty-six megabytes a second whether you populate two megs or four or a hundred. Doubling the DRAM does not widen HBI/1 by one bit. If your problem is that KF1 and Larke are starving each other on the bus at sixty hertz — and Miguel's numbers say they are — then a second bank of DRAM sits there dark. You'd be paying a hundred and forty dollars to install memory the bus cannot reach inside a frame.

**[0926] PS:** That's a bandwidth argument against a *capacity* problem, Cass, and you know it. I'm not asking for more RAM to push more pixels per frame. I'm asking for it to keep more *resident* so I'm not re-streaming assets. The bus feeds the pixels; the capacity holds the level. Different axis.

**[0927] CC:** Then let's talk about what you're re-streaming *from*, because that's the whole reason Astra's RAM math is different from every disc machine you've ever budgeted for. You stream from the Talon cart. Mask ROM at `0x0800_0000`, eight megabytes a second, and — this is the part that changes everything — **zero seek. Execute in place.** Larke fetches instructions and reads data *directly out of the cartridge* over HBI/1. Code does not have to be copied into RAM to run. Read-only tables don't have to be resident — they're already memory-mapped, at full ROM bandwidth, with no latency. On a seeking medium you'd buffer megabytes in RAM to hide the seek. On a cart you don't buffer at all; the cart *is* your read-only working set. So your one-point-five-five megabytes of RAM is only carrying the *mutable* data — decompressed tiles, the writable game state. The immutable half of your world lives in the cart and never touches DRAM.

**[0928] PS:** For a one-megabyte launch cart, sure. What about when carts get bigger? A four-megabyte Talon —

**[0929] EV:** The map already allows the cart window to grow to four megs and beyond, and procurement expects four-megabyte mask ROMs to be economical by mid-decade. So Cass's point gets *stronger* over the life of the platform, not weaker: the bigger the cart, the more of the world lives in ROM at eight megs a second, zero seek, and the less you need resident in DRAM.

**[0930] CC:** And here's the forward-looking piece I want minuted, because it's the real reason two is the right *engineering* answer and not just the cheap one. The day Halcyon moves to a *seeking* medium — an optical disc, whenever that is — the RAM math *inverts.* A disc has hundreds of milliseconds of seek. You cannot execute in place off a disc; you copy into RAM and run from RAM, and you buffer ahead to hide the seek. *That* machine will need four megabytes, or more, precisely because it *can't* do what Astra does. The media choice drives the RAM floor. Astra is a cartridge machine, so Astra's floor is low. Whatever succeeds it that goes to disc will pay for four megs, and it'll be worth it there. But it is not worth it *here*, on a zero-seek execute-in-place cart, where a second DRAM bank mostly duplicates data the cart already serves at bus speed.

**[0931] PS:** I want that prediction in the record with your name on it, Cass, because when the disc console comes and someone's arguing to cheap out on its memory, I'm going to read it back to them.

**[0932] CC:** Put my initials on it. Happily.

**[0933] WA:** Let me test the compromises before we vote, because I don't want anyone leaving here thinking a middle option was ignored. Three megabytes. Miguel?

**[0934] MR:** Don't. Three megs off four-megabit die is six one-meg-by-four parts arranged as an odd bank — you get non-power-of-two RAM sizing, the address decode for the top bank stops being a clean mask compare, and every developer who computes a buffer address by shifting is now writing a special case. It's the worst of both: nearly the cost of four, all the addressing ugliness, and a capacity that no title can *rely* on because it doesn't fall on a clean boundary. The map wants powers of two at `0x0000_0000`. Two or four. Not three.

**[0935] WA:** A two-meg base retail SKU and a four-meg "deluxe" SKU?

**[0936] CC:** Absolute non-starter and I'll fall on my sword over it. The instant there are two memory sizes in the field, the floor is *still two* — because no developer will target the deluxe and lock out the base install base — so you've paid to manufacture a four-meg SKU whose extra memory *no shipping game is allowed to use.* You've fragmented the platform and bought nothing. One memory size. That is the entire point of a fixed console.

**[0937] EV:** There's a cleaner version of Priya's want, though, and I'd rather feed it forward than kill it: **cartridge-side RAM.** The Talon window is on HBI/1 like everything else. A cart can carry its own DRAM or SRAM mapped into that window, and a title that genuinely needs more mutable memory can *pay for it in its own bill of materials* instead of taxing every console ever sold. Battery SRAM's already in the cart spec for saves; work-RAM on-cart is the same idea one size up. That way the base console floor stays honest at two megs, and the handful of titles that truly need more buy it themselves.

**[0938] PS:** ...That I can actually work with. If I can spec a cart with, say, a half-meg of work-RAM for the two or three flagship titles that need it, and the SDK documents how it maps, then the base console at two is survivable. I still don't love it. But cart-side expansion is a real release valve and it doesn't cost the grandmother buying the cheap console anything.

**[0939] DF:** And it's the correct place to put the cost. The title that needs four megs pays for four megs. The eighteen million units that don't, don't. That's the whole economic argument for a fixed console in one sentence.

**[0940] WA:** Elaine, does cart-side RAM fit the frozen map with no changes?

**[0941] EV:** No changes. The cart window at `0x0800_0000` already carries whatever the cartridge decodes onto it — mask ROM, battery SRAM, and now optionally work-RAM — and HBI/1 doesn't care which, it's the same address and byte-enable protocol. We document the mapping convention in the SDK and the *Astra Memory Map & MMIO Register Reference*, and it costs the base platform nothing. It's additive, like everything else on this line is supposed to be.

**[0942] WA:** Then here's where I am, and I'll take the vote. The architecture reserves a hundred and twenty-eight megs of RAM space, so we are not deciding a ceiling — Elaine's map already grew. We're deciding a launch floor. Four megabytes forces eight four-megabit parts at a hundred-and-forty-dollar BOM adder that either breaks the two-ninety-nine price point or ships at a per-unit loss, on the bet that a volatile DRAM curve behaves — a bet Ted won't underwrite and I won't overrule him on. And the technical need for four is real *for a seeking machine* and largely *not real for a zero-seek execute-in-place cartridge machine*, where the cart carries the read-only world at bus speed and the bus, not the capacity, is the binding constraint at sixty hertz. Priya's legitimate residency need is met by cart-side work-RAM, which puts the cost on the titles that need it instead of the whole install base. I'm ruling **two megabytes** the Astra launch floor.

**[0943] WA:** For the record, a show of hands. Two megabytes as the frozen main-RAM floor, cart-side RAM as the documented expansion path.

**[0944] Ferro (minute):** In favor — Ashby, Vosburgh, Castellano, Furlong, Kowalczyk. Opposed — none. Abstain — Sundaram, with a filed reservation (below). **Motion carries.**

**[0945] PS (filed reservation):** I abstain rather than oppose because the cart-side release valve is real and I got it in writing. My reservation: two megabytes will be the visible constraint that most defines what Astra launch games *look like* — it's the reason our scrolling worlds will be tighter than the marketing wants — and I want it on the record that this was a cost decision the engineering supported, not an engineering decision the cost happened to allow. When the successor goes to disc, I expect us to size its memory like we mean it.

**[0946] CC:** Seconded, and I'll say it plainer for the file: two megs is the *right* number for a cartridge console in 1990. It would be the *wrong* number for a disc console in 1996. Nobody should ever read this minute as "Halcyon thinks two megs is enough." Halcyon thinks two megs is enough *for Astra, because Astra is a cart machine.* Different premises, different answer.

**[0947] WA:** So minuted. Action items.

---

**DECISION OF RECORD**

- **Astra (Vega) main-memory floor is frozen at 2 MB** for the 1991 launch and all subsequent Astra board revisions (including the planned cost-reduced Slim). Population is sixteen 1 Mbit (256K×4, 80 ns) fast-page-mode DRAM on the 16-bit HBI/1 bank, per Furlong DR-14-A, topology one. The four-megabit topology and the 4 MB option are rejected on launch-BOM grounds.
- **The 2 MB floor is a hard platform contract.** No Talon title may assume more than 2 MB of *console* main RAM. The `0x0000_0000` RAM window populates `0x0000_0000`–`0x001F_FFFF`; the frozen bases (cart `0x0800_0000`, MMIO `0x1E00_0000`, nest alias `0x1F00_0000`, ROM `0x1FC0_0000`) are unaffected.
- **Cart-side work-RAM is the sanctioned expansion path.** Titles requiring additional mutable memory carry it on-cartridge in the `0x0800_0000` window, on their own BOM. No dual-SKU console memory configurations are permitted.

**ACTION ITEMS**

1. **Furlong / Kowalczyk** — sign the 1 Mbit DRAM volume contract with dual-source second supplier before the 30 May BOM freeze; do *not* commit four-megabit volume for Astra. *(Due 30 May.)*
2. **Vosburgh / Reyes** — publish the frozen low-window populate table and the cart-side-RAM mapping convention into the *Astra Memory Map & MMIO Register Reference* and the *Astra Hardware Architecture Overview*. *(Due rev 0.4.)*
3. **Castellano** — reserve and document the 96 KB Sunrise system RAM footprint in the *Astra Developer SDK & Programming Guide*; specify the cart-side work-RAM detection and mapping API. *(Due SDK M2.)*
4. **Sundaram** — deliver the resident/streamed working-set budget as an SDK appendix so first- and third-party teams size to the 2 MB floor from day one; identify the ≤3 flagship titles that justify cart-side work-RAM.
5. **Reyes** — capture the 66 MB/s three-master (Larke/KF1/Sanderling) bus-contention budget as an errata/known-limitation note; flag any double-buffer compositing hazards for the forthcoming *Astra & Corona Consolidated Errata Sheet*.
6. **All** — Castellano's "media choice drives the RAM floor" prediction is entered into the record and shall be re-read at the successor console's memory review. (See forward reference: the next-generation optical program, when opened.)

**Chair's closing note (Ashby):** Two megabytes is the number every Astra memory map inherits, and by design every *later* Halcyon memory map preserves the Astra low-window bases beneath whatever it adds on top. We are not just sizing a launch board; we are setting the ground floor of a platform that intends to stay binary-honest to its own past for as long as it ships. Choose the floor you can guarantee. We can.

*Meeting adjourned 1108 EDT. Verbatim minutes retained; distribution: Astra program, Architecture, Firmware, Procurement, Cost Eng. — J. Ferro, recording secretary.*
