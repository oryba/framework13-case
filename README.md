[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.com.ua/)

# Framework 13 Lid Cover (The "Why Buy When You Can Print" Edition)

![Framework 13 with custom 3D printed lid cover](images/laptop_main.jpg)

Because apparently my Framework 13 wasn't quirky enough, I decided to slap a 3D printed case on it.

## What Is This?

A snap-on lid cover for the Framework Laptop 13, featuring:
- An orange PETG frame that screams "I make questionable decisions"
- A white PETG sheet that provides the canvas for said decisions
- The Framework gear logo, so maybe the one other FW13 owner (if exists) in Ukraine can recognize a fellow enthusiast
- Zero screws, clips, or any sensible attachment mechanism — just vibes and friction fit

![3D model preview](images/preview.png)

## Bill of Materials

| Item | Quantity | Notes |
|------|----------|-------|
| Framework Laptop 13 | 1 | The victim |
| Orange PETG filament | ~50g | Or whatever color matches your chaos |
| White PETG filament | ~30g | For the sheet and logo parts |
| Soldering iron | 1 | For "welding" (see warnings) |
| Spare filament bits | A few | Welding filler material |
| Patience | Moderate | This is a "quick and dirty" project |

## Model Files

All STL files are in the `models/` directory:

- **`frame.stl`** — The outer orange frame
- **`sheet.stl`** — The white base sheet that sits inside the frame
- **`hex.stl`** — The orange hexagon part of the logo
- **`logo.stl`** — The gear/sprocket shape (white, sits on top of hex)

## Print Settings

Printed on **Creality K1 Max** with:
- Material: PETG (orange for frame + hex, white for sheet + logo)
- Layer height: 0.2mm (nothing fancy)
- No supports needed for individual parts

## Assembly Instructions

1. Print all four parts
2. Dry fit everything to make sure it lines up
3. Place the sheet inside the frame
4. Center the hex on the sheet, then the logo gear on top of that
5. Flip it over and weld from the inside using your soldering iron

### The Welding Process

From the **inner side** of the assembly:
1. Heat up your soldering iron
2. Use small pieces of spare PETG filament as filler
3. Melt the filament into the seams where parts meet
4. Let it cool and solidify

> **Warning: Soldering Iron Hygiene**
> 
> After using your soldering iron for plastic welding, **clean the tip thoroughly and re-tin it** before using it for actual electronics work again. PETG residue on your tip will ruin your solder joints and possibly release fumes when you try to solder.
> 
> Better yet: use a dedicated cheap iron for plastic work, or look into actual plastic welding tools. Your electronics soldering iron will thank you.

## Photos

| Description | Image |
|-------------|-------|
| The final result | ![Main view](images/laptop_main.jpg) |
| Cover view | ![Cover](images/laptop_cover.jpg) |
| Side profile | ![Side view](images/laptop_side.jpg) |
| Frame lock mechanism | ![Frame lock](images/frame_lock.jpg) |

## How It Attaches

The frame has a slight lip that friction-fits over the lid edges. It's not going anywhere during normal use, but I wouldn't recommend using this as a frisbee.

## Disclaimers

**Please read before you blame me for anything:**

1. **This is a quick and dirty project.** I made it in an afternoon. It works, but it's not winning any engineering awards.

2. **Fit may vary.** Framework laptops are pretty consistent, but 3D printers are chaotic little machines. You might need to sand, file, or reprint.

3. **PETG + heat = warping potential.** Don't leave your laptop in a hot car. Actually, don't do that anyway, but especially now.

4. **I am not responsible for:**
   - Scratches to your laptop lid
   - Ruined soldering iron tips
   - Judgmental looks from people who don't understand the maker lifestyle
   - Any warranty implications (though Framework is pretty cool about this stuff)
   - Your sudden urge to print accessories for everything you own

5. **This adds thickness.** Your laptop will be slightly chonkier. Some sleeves may now be too tight. This is a feature, not a bug — you now have an excuse to print a laptop sleeve too.

## Why PETG?

- More heat resistant than PLA (important for a device that generates heat)
- Slightly flexible (helps with the friction fit)
- Looks nice with a slight sheen
- I had it loaded in the printer already

## Contributing

Found a way to make this better? Have a cooler logo design? Made one in a wild color combo? Feel free to open a PR or issue. Or just print your own and post it somewhere — I'd love to see it.

## License

Do whatever you want with this. It's a plastic rectangle with a gear on it. Just don't sue me if something goes wrong.

---

*Made with questionable judgment and a Creality K1 Max*
