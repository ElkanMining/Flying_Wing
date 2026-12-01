# Flying Wing - project list

## Phase 1: Design

- [ ] Pick a reference design (span, sweep, chord, airfoil with reflex)
- [ ] Decide wingspan and target weight
- [ ] Work out the CG location (mean aerodynamic chord, about 15-20% static margin)
- [ ] Size the elevons (about 20-25% of chord, inboard of the winglets)
- [ ] Size the winglets
- [ ] Draw a plan view and save it in `design/`

## Phase 2: Parts list

- [ ] Foam sheet / EPP or a kit airframe
- [ ] Carbon spar
- [ ] Brushless motor (pusher) and prop
- [ ] ESC with BEC
- [ ] 3S LiPo battery
- [ ] 2 x servos for the elevons
- [ ] R88 receiver (bind to the T-Pro)
- [ ] Control horns, pushrods, hinge tape, glue
- [ ] Write `PARTS.md` with links, prices and weights

## Phase 3: Airframe

- [ ] Cut the wing cores / panels
- [ ] Fit the spar and join the halves
- [ ] Cut and hinge the elevons
- [ ] Fit the winglets
- [ ] Make the motor mount and battery bay
- [ ] Cover / tape the wing

## Phase 4: Electronics

- [ ] Install the servos and pushrods
- [ ] Install the motor, ESC and receiver
- [ ] Bind the R88 to the T-Pro
- [ ] Check the motor turns the right way for a pusher
- [ ] Balance at the CG and record the weight

## Phase 5: Elevon mixing on the T-Pro (OpenTX 2.3.14)

- [ ] Create a new model on the T-Pro
- [ ] Set up mixes: CH1 left elevon = Ele + Ail, CH2 right elevon = Ele - Ail
- [ ] Check direction: stick back, both elevons up; stick right, right elevon up
- [ ] Set throws and expo (start small)
- [ ] Set the throttle cut / safe arm switch
- [ ] Set the failsafe on the R88 (throttle off)
- [ ] Back up the model file into `radio/`

## Phase 6: Sim testing in PicaSim

- [ ] Fly a flying wing in PicaSim with the T-Pro
- [ ] Use the same mix and rates as the real model
- [ ] Practise hand launch, turns and landing
- [ ] Note the rates and expo that feel good

## Phase 7: First flight

- [ ] Range check
- [ ] Control surface check and CG check
- [ ] Pick a calm day and an open field
- [ ] Hand launch, trim, fly short laps
- [ ] Write a flight log in `FLIGHTS.md`
- [ ] Adjust CG, reflex and throws after the flight
