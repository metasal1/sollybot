# Sollybot hardware charm — concept brief

Concept for a physical charm or pendant of the locked **Pass 2** Sollybot: a faithful purple Solly kangaroo head with the real kangaroo face. Comparable references: Meta's Charm wearable, and Sanctum's Albus plush.

This is a head charm, not a full plush. Matte vinyl or soft-touch resin, real kangaroo face, no visor, no backpack.

Not a manufacturing drawing. Dimensions are concept targets for a first prototype.

## Form factor

- **Object:** Sollybot head only. Lavender kangaroo head, two big rounded ears, forehead tuft, pale lilac muzzle, pink nose, deep ink eyes and smile, pink inner ears. No body, no backpack, no visor.
- **Size:** about **38 mm wide × 46 mm tall × 16 mm deep**, including ears. Palm-scale, readable as the icon at arm's length, small enough for a keychain or lanyard.
- **Weight target:** keep it under **40 g** so it does not drag a lanyard or snap a key ring. Soft-touch resin and matte vinyl should land well under that at this size.
- **Ears:** rounded tips, thick roots. Minimum ear thickness about **4 mm**, root fillet at least **2 mm**, so the ears do not snap if the charm is dropped or twisted on a keychain. No thin pointed tips.
- **Face:** mould the real Pass 2 face in relief or as crisp colour breaks: snout, pink nose, ink eyes and smile, forehead tuft. Do not add a visor, screen, or mint LED eyes.
- **Attachment:** one seamless bail / loop at the crown, between the ears, integrated into the head rather than glued on. Inner loop diameter about **4.5–5.5 mm** for a split ring or lanyard cord.
- **Tail:** not needed on a head-only charm. A short tail is optional only if a later full-figure charm is made.

## Materials and colours

| Part | Spec | Colour |
| --- | --- | --- |
| Head, ears, outer face | Matte vinyl, or soft-touch coated resin | Lavender Coat `#A98DC5` |
| Muzzle | Same material, inset or pad-printed colour break | Pale Lilac `#DACAE4` |
| Inner ears and nose | Soft enamel or moulded colour | Inner-ear Pink `#EE9FA2` |
| Eyes and smile | Pad print or inlay | Deep Ink `#2B1034` |
| Bail accent | Optional small violet insert on the bail only | Solana Violet `#9945FF` |

Finish should read as a soft toy object, not glossy ceramic and not a robot shell. Solana violet stays a small accent, not the coat.

## sol.new and Milypay tie-in

Embed a passive **NFC NTAG 424 DNA** tag inside the head. No battery required for the tap. The tag can hold a signed URL.

Possible taps:

1. **Onboard:** tap to open [starter.sol.new](https://starter.sol.new) and start a `sol.new` wallet. Useful as a gift or hackathon onboarding object.
2. **Pay or tip:** tap to open a Milypay payment link, including an x402 / AUD payment link, where that flow is live.
3. **Attendee check:** tap to verify a hackathon or Solana ANZ attendee identity, if the event issues the charm.

Keep the tap destination configurable per drop. Do not print a wallet secret on the charm. The tag should point at a URL the issuer controls.

## What to prototype next

- One print of the head at 38 × 46 mm, ears at full thickness, in matte vinyl or soft-touch resin, to check snap risk and bail strength.
- A colour check of the real face against the Pass 2 palette: lavender coat, pale lilac muzzle, pink inner ears and nose, deep ink eyes and smile.
- NFC read test through the vinyl or resin shell before locking the material. Coatings can affect read range; test the actual stack.
