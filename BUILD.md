# Build the one-motor beetle

A beetle on four legs. One small motor turns two cranks, and the cranks walk all four legs forward.

<img src="images/finished.png" width="620" alt="The finished walker: a beetle with an orange domed cover, two eyes, jaws at the front and four yellow legs. The red switch knob sticks up through the cover.">

- Uses about 80 g of filament
- Snaps together, with no screws
- Needs four small solder joints
- Runs on two AAA batteries
- The first version has been printed. This version, with a new body, axles, clips and eyes, has not. Have someone qualified check the design and wiring before you rely on it.

## Parts

<img src="images/exploded.png" width="760" alt="Exploded view with every part named. From the top: eyes, cover, batteries, switch, contacts, deck, motor and cranks, body. The axles, legs and clips are out to the sides.">

### Print these

<img src="images/parts.png" width="760" alt="The printed parts with their names: body, cover, deck, two cranks, four legs, two short and two long axles, four clips and two eyes.">

- 1 body
- 1 cover
- 1 deck
- 2 cranks
- 4 legs, each printed with its knee already joined
- 2 short axles and 2 long axles
- 4 clips
- 2 eyes

### Buy these

<img src="images/bought-parts.png" width="760" alt="The bought parts with their names: gear motor, power switch, battery contacts and two AAA batteries.">

- 1 gear motor: [N20 dual shaft worm gear motor, LA009](https://us.store.bambulab.com/products/n20-dual-shaft-worm-gear-motor), with its lead
- 1 power switch: [XA007](https://us.store.bambulab.com/products/power-switch-module-with-2pin-xh2-54-connector-1pcs), with its 100 mm cable
- 1 set of battery contacts: [AAA contact plates, IA008](https://us.store.bambulab.com/products/aaa-battery-spring-contact-plate-with-ph2-0-connector)
- 2 AAA batteries
- PLA or PETG filament
- Heat-shrink tubing, 2 to 2.5 mm: four pieces, each 15 mm long
- Electronics solder
- Electrical tape

### Tools

- Soldering iron
- Wire cutters and strippers
- Hair dryer or heat gun, for the heat-shrink
- Tweezers

## Print

<img src="images/print-plate.png" width="760" alt="The print plate seen from above with the parts named.">

1. Open `all-parts-dots.3mf` from the project’s `print` folder.
2. Leave every part the way it lies, at full size.
3. Turn supports off, above all in the knees.
4. Print the cranks, axles and clips solid: 5 walls and 100% infill.
5. For the other parts, use these settings:

- Body: 3 walls, 15% infill
- Deck and eyes: 3 walls, 30% infill
- Cover: 2 walls, 8% infill
- Legs: 4 walls, 40% infill

### If you already printed the first version

- Print `1-small-parts-dots.3mf` and `2-body-dots.3mf`. They hold the new axles, clips, eyes and body.
- Keep your legs, cover, deck and cranks.
- Your old legs have no dots. Treat the two with shorter feet as the one-dot legs.

## Put it together

The parts you’re adding are in color. Parts already in place are pale.

### 1. Free each knee

<img src="images/step-01.png" width="620" alt="The two kinds of leg. One has one dot on the thigh and a shorter foot; the other has two dots and a longer foot. The knee is where the thigh meets the shin.">

1. Hold the shin and wiggle the thigh until the knee gives.
2. Keep working it until it swings freely.
3. Sort the legs into two pairs. Two have longer feet and two dots. Two have shorter feet and one dot.

### 2. Cut and strip the wires

<img src="images/step-02.png" width="620" alt="Two cables. The switch cable is cut into a 65 mm piece for the batteries and a 35 mm piece for the motor. The small white plug is cut off the battery contacts.">

1. Leave the batteries out until step 9.
2. Cut the switch’s 100 mm cable into a 65 mm piece and a 35 mm piece.
3. Snip the small white plug off the battery contacts, close to the plug.
4. Strip 5 mm from every cut end.

### 3. Join the motor lead

<img src="images/step-03.png" width="620" alt="The motor lead joined to the 35 mm cable piece with tape, red to red and black to black. The plug at the other end goes to the switch.">

1. Join the 35 mm piece to the free ends of the motor’s own lead, red to red and black to black.
2. Only twist and tape these for now. You may need to swap them in step 9.

### 4. Lower the motor into the body

<img src="images/step-04.png" width="620" alt="The motor above the open body, with its plug end pointing at the jaws.">

1. Plug the motor’s lead in first.
2. Set the motor in the body with its plug end toward the jaws.

### 5. Push a crank onto each shaft

<img src="images/step-05.png" width="620" alt="A crank on each side of the body, lined up with the motor shaft. One pin points up while the other points down.">

1. Line up the flat in the crank with the flat on the shaft.
2. Hold one crank while you push the other one on.
3. Check that the two pins point opposite ways.

### 6. Drop the contacts into the deck

<img src="images/step-06.png" width="620" alt="The deck seen from the back with three metal contacts above their slots. The bridge plate goes at the front of the battery box. At the back, the spring plate goes by minus and the flat plate by plus.">

1. Put the bridge plate at the front of the battery box. Its spring goes by the − mark.
2. At the back, feed the bare wires down through the openings first.
3. Put the spring with the black wire by the − mark, and the flat plate with the red wire by the + mark.

### 7. Solder the battery lead

<img src="images/step-07.png" width="620" alt="The deck with the battery wires in place. Black runs along the minus side and red along the plus side, each under two small lips.">

1. Slide 15 mm of heat-shrink onto each wire of the 65 mm piece.
2. Solder red to red and black to black. Shrink the tubing over each joint.
3. Bring each wire up through the notch on its own side of the deck: black by −, red by +.
4. Tuck the wires along the battery box, under the small lips.

### 8. Click in the switch and the deck

<img src="images/step-08.png" width="620" alt="The switch above the front of the deck. One edge goes under two fixed lips and the other clicks past a springy latch.">

<img src="images/step-08b.png" width="620" alt="The deck, with the switch and contacts on it, above the body. The motor cable comes up through the front hole and plugs into the front of the switch.">

1. Slide the switch under its two fixed lips. Press the other edge past the springy latch.
2. Plug the battery cable into the socket next to the battery box. Fold the spare wire on top of the deck.
3. Bring the motor cable up through the front hole and plug it into the front socket.
4. Press the deck into the body until its sides click. No wire should run beside the cranks.

### 9. Put in the batteries and test

<img src="images/step-09.png" width="620" alt="Two batteries above the battery box, pointing opposite ways, with plus and minus marked.">

<img src="images/step-09b.png" width="620" alt="Side view with the jaws on the left. An arrow shows the top of the crank moving toward the jaws.">

1. Match + and − to the marks, then switch on.
2. Watch the cranks. Their tops should move toward the jaws.
3. If they go the other way, switch off and swap the two taped motor wires.
4. Switch off and take one battery out. Slide heat-shrink onto the motor wires, solder them, then shrink it over the joints.

### 10. Put an axle through each leg

<img src="images/step-10.png" width="620" alt="Two legs with their axles and clips lined up. The short axle has one dot and goes with the one-dot leg. The long axle has two dots and goes with the two-dot leg.">

1. Work on the table. Match the dots: short axles go with the one-dot legs, long axles with the two-dot legs.
2. Push the axle through the hole at the top of the thigh, from the side the foot points to.
3. Snap a clip into the groove at the end of the axle.
4. Check that the leg swings freely.

### 11. Drop in the one-dot legs

<img src="images/step-11.png" width="620" alt="The open body with the jaws toward you. The front left and back right notches have one dot. The front right and back left notches have two dots.">

<img src="images/step-11b.png" width="620" alt="The two one-dot legs above their notches, front left and back right with the jaws toward you.">

1. Turn the body so that the jaws point toward you.
2. Put the one-dot legs at the front left and back right. The dots on the body show the same places.
3. Press each axle block down into its notch, with the springy strips inside the wall. It should sit just below the rim.
4. Snap the leg’s crank clip onto the crank pin, right against the crank.

### 12. Drop in the two-dot legs

<img src="images/step-12.png" width="620" alt="The two two-dot legs above their notches, front right and back left with the jaws toward you.">

1. Keep the jaws toward you. These legs go at the front right and back left.
2. Press the axle blocks down as before.
3. Snap their crank clips onto the same pins, outside the first pair.
4. Pull on each leg. The axle blocks should not move.

### 13. Fit the eyes and the cover

<img src="images/step-13.png" width="620" alt="The cover above the body and the two eyes above their pegs.">

1. Press the eyes onto their pegs.
2. Put the battery back and switch on for a moment. Check that nothing rubs, then switch off.
3. Press the cover down until the front and back tabs click. The cover also holds the four axles down.

### 14. Set it down and switch on

<img src="images/step-14.png" width="620" alt="Side view with the cover lifted at the back first.">

1. Start on a flat, hard, slightly grippy surface. The feet lift only about 3 mm.
2. If a leg jams, switch off at once. A stalled motor gets hot.
3. To change the batteries, switch off, then lift the cover at the back and then at the front.

## If something isn’t right

- **Nothing moves.** Check that the batteries match the marks and both plugs are pressed in.
- **It walks backward.** Switch off, take the batteries out and swap the two motor wires.
- **A leg drags or sticks.** Switch off and work that knee until it swings freely.
- **A leg comes off.** Check that its axle clip sits in the groove and its crank clip is fully on the pin.
- **Something rubs.** Look for a wire beside the cranks and move it on top of the deck.
