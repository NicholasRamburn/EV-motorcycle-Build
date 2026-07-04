# EV-motorcycle-Build
72V electric motorcycle - custom battery pack, BLDC drivetrain, custom motor-controller tuning

## System Overview
| spec | detail |
|------|--------|
| Platform | Yamaha 2017 WR250F |
| Motor | QS 138 70h V3 |
| Controller | Fardriver ND72850 |
| Battery | RS50 21700 cells (20s10p configuration) |
| Range | 130km (estimated) |
| Top Speed | 100-110km/h (estimated) |

## Build purpose, why did I build this?
This build isn't just something to sit pretty on a resume, my whole life I've been fascinated with movement and how society molds transportation. I decided to build this project as an exersise to demonstrate my ability as an engineering technician to face and solve problems, and to materialize my ideal mode of transportation; something clean, quick, simple, and efficient.
## Key design decisions
Every decision in this build has been made with simplicity and efficiency in mind. The motor model is widely used for motorcycle builds and has some aftermarket support giving me more flexibility in its implementation. The motor mounts are CNC machined and designed to fit near universally in 250CC and 450CC dirtbike frames mounts. The controller model was chosen to give good headroom for any desired power upgrades in the future, and also ensured that I wouldn't have to worry about controller overheating since its graded for much higher current than I'll be running through it. The internal architecture of the battery was designed to allow for a very standard size steel case, allowing it to be swapped to other projects or builds in the future. The donor frame also has good aftermarket and OEM support making the tuning and bike maintenance (bushings, bearings, bolts, linkage etc...) aspects straightforward. I also valued getting a newer model frame, which are typically lighter due to them being made of aluminum instead of steel. The lower weight results in efficiency improvements as well as performance improvements, letting me get as much value from my powertrain as possible.

## Issues overcome
The main faults faced during this build can be classified into two categories, mechanical and electrical. On the mechanical front the fitment of the controller and battery proved to be a challenge. The controller had no available space in the frame to be mounted so it needed to be relocated. I chose to fabricate custom mounts and mount the controller in the subrame of the bike under the seat. This way it would get adequate ventilation and would still remain protected from the elements and any road debris. The battery was the next issue, the frame had a multitude of mounts available so in keeping with the build emphasis of simplicity I decided to design a panel structure that would bolt together utilizing the existing mounts rather than a complex welded internal frame. Using a 3D modelling software im modelling the panels necessary and will have them CNC cut out of high strength aluminum to save weight compared to steel. This will make assembly easier and will be lighter, resulting in an increase in power efficiency. On the electrical front there were a couple things that needed correcting. The first time I tried to turn the bike on it failed to boot, the bluetooth diagnostics transmitter was also failing to send a signal, the LED it has wass also not getting power. At this point I knew the controller was likely failing to recieve power properly, after some research and diagnosing I came to the conclusion that the ignition wires were at fault. The internal wiring of the controller only allows it to boot if the circuit is completed across the ignition wires. I managed to find an ignition that would complete the circuit and wired it into the circuit according to the wiring diagram. This fixed the issue and I managed to boot the system.


## Build photos:
