# Keyguard Designer — Changelog

## Unreleased (next release)

## Version 113

- **The designer can now choose the dovetails for you.** Set "split line type" to "automatic dovetails". The designer finds where the bars, cells and other openings cross the split line, and gives each piece of plastic between them its own whole dovetails, with at least one wherever one fits, including the top and bottom edges. No dovetail is cut through by an opening, so there are no loose slivers. Along the grid they are evenly spaced, with one wherever a rail meets the split, if the rail the split runs along is wide enough. With "split line location" at 0, the split is on the rail nearest the middle of the keyguard, or on the next rail to either side if that one has at least 10 mm more solid plastic to join, for example because a merged cell or a wide opening crosses the middle one. That makes one half bigger, so it is only done when neither half would be longer than 170 mm, and the Console tells you when it happens, and what to set "split line location" to if you want the middle rail instead. The Console tells you how many dovetails there are and how wide. "Dovetail width" and "slide dovetails" aren't used.
- **New: trapezoids, a joint that is easier to put together.** Set "split line type" to "automatic trapezoids". They are placed the same way as automatic dovetails, but they get narrower toward their tips, so the two halves push straight together. They don't lock, so you need to glue them, and they hold better than a glued flat edge. They also work on thinner rails: 2.3 mm, where automatic dovetails need 2.6 mm.
- **Dovetails can now be up to 8 mm wide**, and "slide dovetails" now goes from -7 to 7, so you can still place the wider ones anywhere.
- **Dovetail joints are easier to put together.** The bottom edges of the joint now have a small chamfer, on both halves, and the sharp corners of the dovetails are slightly rounded. This includes designs you have already saved.
- **"Tightness of dovetail joint" now goes from -1 to 1.** Use the looser settings if your printer puts down too much plastic and the halves won't go together.
- **Dovetails in portrait are now full size when "split line location" is 0.** They were only half as deep as they should be. If you have already printed one half of a keyguard like this, print both halves again, because the new half won't fit the old one.
- **"Show split line" now shows where the keyguard is really split** when the split line location is 0 and the grid isn't in the middle of the screen, and the distances in the Console are right when the case opening has unequal sides.
- The Console tells you when the rails at the split line are thinner than the 4 mm that dovetails work best on.

## Version 112

- **You can now print a case opening test before you print a keyguard.** Set "generate" to "case opening test" for a thin frame, 1 mm thick and 15 mm wide, the size and shape of your case opening, with its rounded corners and any tabs or notches you added to its edge. It prints quickly. Lay it in the case: if it drops in without bending and leaves no gap, your case measurements are right. It needs "have a case" set to "yes".

## Version 111

- **A keyguard frame in portrait is now split where the split line is shown.** It used to be cut on the other side of the middle: a split line location of 30 cut the frame 30 mm below the middle instead of 30 mm above it. Frames in landscape, frames split at 0, and keyguards were always cut in the right place. If you have a saved design for half of a frame in portrait, check where it is split before you export it again, and print both halves from the same version, because the cut has moved.

## Version 110

- **The designer now adds its own supports for 3D printing, called print fins, wherever the outer edge of the keyguard hangs over the build plate.** That means the underside of a sloped edge, raised tabs, mini tabs, and small shelves that stick out from the edge above the build plate. Without something to hold them up, they print badly. The designer adds thin fins under them, joined together along the build plate, and a thin wall under the outer edge where the underside is flat or nearly flat. They stop just short of the keyguard, so they pull away afterward. Pliers help. You'll see them in the 3D view and they are in the file you print. Print the keyguard with its back on the build plate, and leave your slicer's own supports turned off. An underside that rises at 40 degrees or more, such as a chamfer, prints well without help and gets no fins.
- **This includes designs you have already saved**: they will have print fins, where they need them, the next time you export them. If you print your keyguards face down, set the new "add print fins" setting, in Keyguard Basics, to "no". Laser-cut keyguards, and keyguards with nothing hanging over the build plate, don't change.
- **Raised tabs are now exactly as long as you set them.** A raised tab with a flat end, meaning its ramp reaches "raised tab height" before the end of the tab, used to come out short: by up to 2.5 mm in the web app and half a millimeter in OpenSCAD. The standard raised tab, 8 mm long with a 30 degree ramp, has no flat end and was always the right length. If you have a saved design with longer or steeper raised tabs that fits well, its tabs will be longer the next time you export it. To keep them as they were, measure a printed tab and set the length to that.

## Version 109

- **A new design now covers the home button and the camera.** "expose home button" and "expose camera" now start at "no". A keyguard fits one layout in one app, so a swipe up from the home bar, or a press of the home button, only takes the user somewhere the keyguard doesn't fit; covering them prevents that. The ambient light sensors have their own setting and are still exposed. Designs you have already saved keep whatever they were saved with, so nothing you have made changes.

## Version 108

- **New variable sat: the screen area thickness.** You can use it in the "my … openings" settings and in `openings_and_additions.txt`. The notes in `openings_and_additions.txt` no longer list rh, which had stopped working.
- The designer now tells the Keyguard Designer web app the value of every variable you can use in the "my … openings" settings, so its Custom Openings panel can show and draw an opening written with any of them, and check the names you type. Nothing about the keyguard changes, and there is nothing different to see in OpenSCAD.

## Version 107

- **Pixel measurements now work on the Samsung Galaxy Tab Active 2.** The designer had the wrong number of pixels for its screen, 1920 x 1200 instead of 1280 x 800, so openings and bars measured in pixels landed in the wrong place. Designs for this tablet measured in millimeters were right and haven't changed. If you measured one in pixels, open it again and check it against your screenshot, because its openings will move.

## Version 106

- The designer now tells the Keyguard Designer web app where the edges of a keyguard frame's opening for the keyguard are, exactly as it cuts them. On a keyguard on posts, the frame's notches for the post make that opening taller than the keyguard, and **Snap** on the app's “by eye” tab now lines openings up with its real top and bottom. Nothing about the keyguard or the frame changes, and there is nothing different to see in OpenSCAD.

## Version 105

- The designer now tells the Keyguard Designer web app where the edges of a keyguard made for a keyguard frame are, exactly as it builds the keyguard (including where a keyguard on posts is trimmed to an exposed bar), so that **Snap** on its “by eye” tab can line openings up with them. Nothing about the keyguard changes, and there is nothing different to see in OpenSCAD.

## Version 104
- **A keyguard frame now has a groove only where the keyguard has a latch to click into it.** The frame used to have grooves along the top and bottom of the keyguard's opening whatever you chose, and grooves along both sides for any keyguard with snap-in tabs, even with "snap in tabs on left and right edges of keyguard" set to "no". Now each groove follows its latch: no latch on an edge, no groove there. A keyguard on posts has its latch on its bottom edge only, and the frame has a groove for it along the bottom of the opening. If "snap in tab on top edge of keyguard" is also set to "yes", the frame has a second groove along the top, so the keyguard can go into its frame turned 180 degrees.
- **A keyguard on posts now has latches on its left and right edges whenever "snap in tabs on left and right edges of keyguard" is set to "yes"**, halfway up each side, with matching grooves in the sides of the keyguard frame. They used to appear only when your design exposed a bar along the bottom of the screen. This setting is "yes" unless you changed it, so if you made a keyguard and frame on posts, open the design again and export both once you have this version, or set it to "no" to keep them as they were.

## Version 103
- **Screen openings cut through a keyguard frame are now treated just like the grid's cells and bars.** Where the frame covers part of the screen, an opening from Custom Openings, the "my screen openings" setting or the screen openings in `openings_and_additions.txt` was cut through the frame with the keyguard edge chamfer. It now gets the cell edge chamfer, as the cells and bars do, and it is no longer cut through the frame at all when "cut cell openings and bars through frame" is set to "no". Ridges, bumps and other raised shapes on the frame are unchanged. If you made a keyguard frame with screen openings, open the design again and export the frame once you have this version.

## Version 102
- **A keyguard on posts with nothing exposed along the top of the screen now goes into its keyguard frame either way round.** Its post sits on the keyguard's own top edge, so the frame has a notch for the post along the top of the keyguard's opening, about half the keyguard's thickness deep. The frame now has the same notch along the bottom, and the keyguard is that much longer at the bottom to fill it, so it fits turned 180 degrees and its latch still reaches the frame either way. The opening in the frame ends up a few millimetres taller than the height you entered. Keyguards that expose a bar along the top of the screen already went in either way round and are unchanged. If you made a keyguard and frame like this, open the design again and export both once you have this version.
- **A keyguard on posts that exposes a bar along the bottom of the screen now has latches on its left and right edges**, with matching grooves in the sides of the keyguard frame, in place of the latch on its bottom edge, and it now ends along the top of the bottom bar, just as it ends along the bottom of a bar exposed at the top. The bottom bar's opening could take away all the plastic under that latch, leaving it as a loose sliver attached to nothing, and the keyguard's sides were left hanging below the bar as two thin prongs. The side latches sit halfway up the sides, so they line up whichever way round the keyguard goes. If you made a keyguard and frame like this, open the design again and export both once you have this version.
- **You can now swing a keyguard on posts up out of its keyguard frame to see how it goes in and out.** With the keyguard shown in its frame, the new setting Rotate keyguard on posts, under Keyguard Frame Info, turns it up on its posts from 0 to 120 degrees, 15 degrees at a time. If the keyguard would run into the frame at the angle you choose, the Console says so and tells you roughly how far it can swing before it does. A keyguard whose post sits on its own top edge usually clears the frame to just past upright. The latches are left out of this check, because they are meant to click past the frame.

## Version 101
- **A keyguard frame now has its slide-in tabs.** With slide-in tabs as the mounting method, a keyguard frame came out with no tabs at all: they were being placed along the edges of the keyguard that sits inside the frame, where the frame's own border swallowed them. They now stand on the outside edge of the frame, just where they would be on a keyguard without a frame. If you made a keyguard frame with slide-in tabs, open the design again and export the frame once you have this version.
- **A keyguard frame for a keyguard mounted on posts has its second pair of post openings back.** Since version 82, the frame had openings for the ends of the keyguard's post only at the top of the keyguard's opening. It now has a second pair at the bottom, turned 180 degrees from the first, as it did before version 82, so the keyguard can go into the frame either way round. A keyguard whose post sits on or near its own top edge, which is where the post goes when your design exposes no bar along the top of the screen, still fits only one way round, because the frame's opening has a notch for the post along its top edge only. If you made a keyguard frame for a keyguard on posts, open the design again and export the frame once you have this version.

## Version 100
- The designer now tells the Keyguard Designer web app where the edges of the grid are, and where the lines that gt and gb measure lie, so that **Snap** on its “by eye” tab can line openings up with the grid's edges and write gl, gr, gt, gb, gw and gh into the openings it lines up. Nothing about the keyguard changes, and there is nothing different to see in OpenSCAD.

## Version 99
- **New shape: the support, a flat bar that stiffens the keyguard across an opening.** Unlike a ridge, a support never stands above the keyguard: it is exactly as thick as the keyguard where it lies, so on the screen area it is as thick as the screen area, and on a thicker border as thick as the border. Everywhere it meets plastic it gets fillets, at the wall of every opening it crosses and at the plastic between them, so each opening it divides keeps rounded corners like the rest. Where two supports cross, the corners where they meet are filleted too. Its top edges are beveled to match the openings around it. You can write one in screen openings, case openings or tablet openings, in `openings_and_additions.txt` or the matching "my … openings" setting, as the shape `"support"`. Its corner value is the radius of its fillets (0 for square corners). It is 2 mm wide and 10 mm long unless you give it a width and a length. Its x and y are the middle of its starting end, or its middle with the "C" anchor. It runs only across or up and down: a direction of 0, 90, 180 or 270 degrees, and a support at any other angle is skipped with a warning in the console. Laser-cut keyguards get supports too. In desktop OpenSCAD, a design with a support previews about as slowly as it renders, because the support has to see the finished keyguard to know where its fillets go.
- **New grid variables gl and gr: the left and right edges of the grid.** They join gw, gh, gt and gb, and are measured the same way as a screen opening's x, in millimeters or pixels as appropriate, so gr minus gl is the grid width. You can use them in `openings_and_additions.txt` and in the "my … openings" settings, for example to center an opening on the grid at x = (gl+gr)/2.
- **New variable bw: the width of the bars.** It is the width the status bar, message bars and command bars are actually cut at: the app's width, less any left or right edge compensation for tight cases that reaches past the case border. Like the other app variables it is in millimeters or pixels as appropriate, and you can use it in `openings_and_additions.txt` and in the "my … openings" settings.
- The designer now tells the Keyguard Designer web app where the middle of the grid is, so that **Snap** on its “by eye” tab can line openings up with it. Nothing about the keyguard changes, and there is nothing different to see in OpenSCAD.

## Version 98
- **Nothing on a keyguard mounted on posts reaches past the posts toward the top of the case any more, so the keyguard can always swing on them.** The keyguard has always been cut off at the posts, but a case addition reaching more than half a millimeter past the side of the case opening kept the part of it that lay beyond the posts. So did ridges, raised text and additions thinner than the keyguard that were placed beyond the posts. Everything between the posts and the top of the case opening is now cut away, whatever it is; only the posts themselves remain there. Nothing changes below the posts. If you made a keyguard with posts that had something beyond them, open the design again and export it once you have this version.

## Version 97
- **Ridges and other raised shapes no longer stick out underneath the keyguard.** Where the underside of the keyguard is cut away (under a sloped keyguard edge, at the case-to-slope step, or by a "my case additions" shape that thins the keyguard from below), a ridge, bump or other raised shape placed above that spot used to poke out below it. These cuts now trim raised shapes too, so the underside keeps the shape you designed and the keyguard still sits flat on the case. A ridge that crosses an opening still reaches down through it, as before.

## Version 96
- **Screen openings now follow the surface they sit on when your keyguard is thicker than its screen area.** An opening or addition placed past the edge of the screen area, over the thicker border around it, used to be cut and built from the height of the screen area. A ridge there ended up hidden inside the plastic and stuck out underneath the keyguard, and a hole lost the bevel on its top edge. Now the part of an opening that is over the border is cut from the keyguard's top surface, just as a case opening is, with its top edge beveled on both sides. A ridge, bump or other raised shape that reaches the border keeps one flat top: it stands its full height above the border, and wherever it passes over the screen area it is filled down to meet it. This applies to Custom Openings, the "my screen openings" setting and the screen openings in `openings_and_additions.txt`. Openings and additions that sit entirely on the screen area are unchanged, and so is any keyguard whose screen area is as thick as the keyguard. If you have a design with a ridge that crosses the edge of the screen area, it now comes out taller on the screen side, so that it stands its full height above the border too.

## Version 95
- **All of the case variables in the openings and additions notes now work in the "my screen openings", "my case openings", "my case additions" and "my tablet openings" settings.** Using case height (**c_h**), case width (**c_w**), case corner radius (**c_cr**), case to screen depth (**ctsd**) or sloped edge width (**sew**) in one of these settings used to stop the keyguard from rendering at all, with "Unknown identifier" in the console. They now work there just as they do in `openings_and_additions.txt`.

## Version 94
- **Raised tabs are now exactly as thick as your "preferred raised tab thickness".** A raised tab that is all ramp with no flat section on top — which is how the tabs come out with the designer's standard settings, and always the case with a ramp angle of 0 — used to come out 1 mm thicker than the setting. The designer would also quietly make a tab thinner than you asked if it would have stood more than 1 mm above the top of the keyguard. Now every tab is built at the thickness you enter, however thick that is. If you made a keyguard with ramped raised tabs before this version and want the same tab when you print it again, add 1 mm to its preferred raised tab thickness (from 2 to 3, for example). The ready-to-print designs have been changed to 3 mm, so they print exactly as before. A tab with embedded magnets is still made thick enough to hold them.
- "Show split line" no longer tells you to set it to "no" before rendering your design. The split line only ever appears on screen while you design; it is never part of a rendered keyguard or a file you export, so you can leave it on.

## Version 93
- **Light-sensor openings are in the right place again on the iPad Pro 13-inch (M4 and M5), the iPad Air 11-inch (M2, M3 and M4) and the iPad Air 13-inch (M2, M3 and M4).** Since version 78, a mistake in the designer's list of light-sensor positions gave each of these tablets another model's openings: small holes in the border where there is no sensor, with the real sensors covered, which can upset the screen's automatic brightness. Each tablet now gets its own. If you made a keyguard for one of these iPads with "expose ambient light sensors" set to yes, open the design again and export it once you have this version.
- **The Tobii-Dynavox I-16 now gets its light-sensor openings.** It wasn't getting any, even with "expose ambient light sensors" set to yes.

## Version 92
- **Cell inserts now fit circular cells.** With the cell shape set to circular, a cell insert used to come out as a disc the size of the cell width and height settings rather than the cell diameter, so it did not fit the hole it was made for. It is now sized from the cell diameter, with Braille, engraved text and the finger opening placed within it, and your tightness of fit applies just as it does to a rectangular insert.
- **A cell insert's finger opening is now centered when the insert carries no Braille or engraved text.** It used to sit low, leaving room for Braille that was never there.

## Version 91
- The pink marker on a highlighted opening now stops at the keyguard's surfaces in the Keyguard Designer web app. It used to stand about 2 mm proud of the front and back, because the marker is drawn from the same shape that cuts the opening and that shape is deliberately longer than the keyguard so it cuts cleanly through — which meant the bar of pink hid the very chamfer or slope you highlighted the opening to look at. Nothing about any keyguard changes, and there is nothing different to see in OpenSCAD.

## Version 90
- Fixed: **laser-cut designs now honor the "trim to rectangle" settings.** Asking for the first layer for an SVG/DXF file gave you the whole keyguard, ignoring the lower-left and upper-right corners you entered, even though the same settings trimmed the keyguard shown in OpenSCAD. The SVG you export for laser cutting is now trimmed to the rectangle you asked for.

## Version 89
- New **Keyguard Inset Info** section, for apps that have been shrunk to sit inside a white border rather than filling the whole screen. Turn on "keyguard inset mode" and enter the size of the border down the left side and the border across the bottom — in pixels measured off your screenshot, or in millimeters, whichever is easier. The right border is taken to match the left and the top to match the bottom, so those two numbers are all it needs. The designer then lays the grid, the bars, and any millimeter measurements in your openings and additions file out against the app instead of against the screen. The camera and home button cutouts, the fit of the keyguard in its case, and your imported screenshot all continue to use the real screen, so nothing about how the keyguard sits on the tablet changes. Measurements you give in pixels still start at the corner of the screenshot, since that is where a graphics program measures from.
- `openings_and_additions.txt` gains four variables for the app's own edges — **aw** (app width), **ah** (app height), **at** (app top) and **ab** (app bottom) — which work exactly like the grid's **gw**, **gh**, **gt** and **gb**, in millimeters or pixels to match your unit of measure for the screen. **at** and **ab** are measured from whichever corner your "starting corner for screen measurements" names, so they swap over when you change it: from the upper-left corner **at** is the near edge and **ab** the far one, and from the lower-left corner it is the other way round — the same way **gt** and **gb** already behave. Without keyguard inset mode the app fills the screen, so all four are simply the screen's width, height and edges; with it on they follow the app.
- New **hide app region** setting in the Keyguard Inset Info section, which works the way **hide the grid region** and **hide the screen region** already do: it removes the whole of the app's area from your design, leaving everything outside it. In keyguard inset mode that means the border around the app stays behind. Without keyguard inset mode the app fills the screen, so it removes the same thing hiding the screen region would. It applies to the keyguard frame as well as the keyguard, so both halves of a framed design agree about what is hidden.
- Fixed: **laser-cut designs now honor "hide the screen region", "hide the grid region" and "hide app region".** On a laser-cut keyguard those settings could not remove anything — asking to hide the screen region gave you a solid panel with only the grid missing, instead of the opening you get on a 3D-printed keyguard. All three now cut the same area they cut in 3D. This applies to the SVG you export for laser cutting, from OpenSCAD or from the web app.
- The designer now also reports the app's size to the Keyguard Designer web app, so that its **by eye** opening editor can place openings against the app when your screen measurements are in millimeters, and agree with the openings you type on the other tab. Nothing about the keyguard changes, and there is nothing different to see in OpenSCAD.

## Version 88
- Edge compensation for tight cases now works on designs that use a keyguard frame. It used to be ignored whenever a frame was turned on, so the openings ran the full width of the screen and cut right through the sides of both the keyguard and the frame.

## Version 87
- Adds the information the Keyguard Designer web app’s new **by eye** opening editor needs in order to work when your screen measurements are in pixels. Nothing about the keyguard changes, and there is nothing different to see in OpenSCAD.

## Version 86
- "Move screenshot horizontally" and "move screenshot vertically" now move the screenshot by the number of millimeters you enter. They were moving it only a tenth of that, so any small adjustment looked like it did nothing at all. The instructions printed in the Console now keep a tenth of a millimeter as well, instead of rounding the suggested border to the nearest whole millimeter.

## Version 85
- "First two layers only" now applies to the keyguard **frame** as well as the keyguard, so you can print a quick two-layer test of a frame to check its fit before committing to the full print. It carries through to the two halves of a split frame as well.
- Fixed: with the number of rows or columns set to 0 there is no grid, so "hide the grid region" now leaves your design alone. It used to cut out the area the grid *would* have occupied.
- "Hide the grid region" and "hide the screen region" now apply to the keyguard **frame** as well as the keyguard. Previously the frame kept that material even though the keyguard had it removed.

## Version 84
- Removed `tab1-4` from the list of case addition shapes in `openings_and_additions.txt`. The designer has never supported a shape by that name, so asking for one simply produced nothing.
- If you use a case addition shape name the designer doesn't recognise, it now tells you so instead of quietly leaving that item out of your design.

## Version 83
- Openings and additions marked for highlighting (`"#"`) are now highlighted when you generate a keyguard **frame**, not just a keyguard. Previously a highlighted item simply didn't show up while the frame was being displayed. This covers everything the frame itself carries: openings placed in the screen area or the case area, plastic added to or subtracted from the frame edge, and tablet openings.
- Fixed: a tablet opening now cuts all the way through a keyguard frame. It was only being cut to the *keyguard's* thickness, so on a frame thicker than the keyguard it left a blind pocket with a floor in it instead of an opening.
- Fixed: when your design has a frame, tablet openings and case additions are now applied only to the frame — the part that actually carries them. The keyguard was also being cut for the same tablet openings (leaving a second, shallower hole with its own chamfer) and slotted for clip-on strap pedestals it never receives.

## Version 82
- The controls to slide the keyguard within its frame now take a distance in millimeters (entered in a number box, in 0.5 mm steps) instead of a percentage of the frame — so you can position the keyguard by the exact amount you want.
- Frame posts now attach the keyguard to its frame correctly when the keyguard is slid within a widened frame: the frame's post slots and relief openings track the keyguard's position, the relief is squared to clear the posts, and cells/bars extend through the frame where they overlap it.
- Fixed a bug where a frame post (and its matching slot) could float above the top edge of the keyguard instead of meeting it.
- The top and bottom edges of the frame's post-relief opening are now chamfered.

## Version 81
- Added controls to slide the keyguard left/right or up/down within its frame, so the keyguard can cover just part of the screen while the frame covers the rest.
- When the keyguard is slid so the frame covers part of the screen, openings placed in the screen area now also cut through the frame — so an opening lands correctly whether it falls on the keyguard or on the frame.

## Version 80
- Fixed a bug that prevented ridges from being produced around certain combinations of merged cells.

## Version 79
- Removed all MakerWorld-specific support — the `MW_version` global and the `show_screenshotMW` code path are gone; locally rendered designs no longer need a "Maker World" flag
- Added support for the Samsung Galaxy Tab Pro 12.2
- Added a `slope_gap` parameter to the sloped keyguard edge for finer fit control on screen-protector mounting
- Renamed the `screenshot_file` parameter to `screenshot_filename`
- Renamed the `mounting_method` value "No Mount" to "- none -" for clearer presentation in the Customizer dropdown
- Added clear error messages when a laser-cut keyguard is paired with Raised Tabs or Clip-on Straps, instead of the previous silent fall-through to "Customizer settings"
- Reworked sizing of the closed-ridge family (`rridge`, `crridge`, `hdridge`) and the cell-ridge wall — ridge dimensions are now inner-based, slope and chamfer no longer bloat the inner dimension, and the ridge wall extends through the full keyguard depth
- Reworked ridges around merged cell groups (L-shaped and cross-shaped merges): per-end convex/concave corner classification, inner rounding driven by the cell corner radius, chamfered top edges, full-length sides, and enlarged concave corners
- Fixed bug where a rectangular merged cell group (e.g. a 2×2 block) produced a small free-floating ridge fragment in the middle of the opening; interior bridge transverses are now suppressed
- Updated the "Customizer settings" console output: `screenshot_filename` is now reported under Special Actions and Settings (replacing the dropped `screenshot_file`), and `post_extension_distance` is now reported under Keyguard Frame Info

## Version 78
- This release is all about supporting the new Volksswitch Keyguard Designer Web App — you no longer need to install OpenSCAD to do keyguard design
- The web app will very likely be acceptable to the individuals who manage your company- or district-managed computer

## Version 77
- Added the ability to put raised tabs on the top and bottom edges of a keyguard or keyguard frame
- Snap-in tabs for keyguards in frames are now a function of the screen area thickness rather than the keyguard thickness
- Outer arcs placed in the screen region are now sensitive to cell chamfer values, and those in the case region are sensitive to keyguard chamfer
- Outer arcs can be applied to a depth less than the full depth of the keyguard
- Introduced a new design for the `openings_and_additions.txt` file to reduce confusion and add new capabilities; the keyguard designer supports both the new and the original versions of the O&A file

## Version 76
- Changed the color used to display a keyguard along with its frame from red to transparent pink
- Added support for displaying where the frame will be split without first generating frame halves
- Added reporting in the console for how far in mm the split will occur from the left and top side of the keyguard/frame
- Moved horizontal and vertical "tightness of fit" options from the Special Actions and Settings section to the Keyguard Frame section — they now only affect the keyguard when it is mounted in a frame
- Changed the horizontal and vertical "tightness of fit" options to run from -1.0 to 1.0
- Changed the "insert tightness of fit" option to run from -1.0 to 1.0
- Changed the "tightness of dovetail joint" option to affect the second half of keyguard rather than the first
- Changed the "tightness of dovetail joint" option to run from -0.5 to 0.5

## Version 75
- Added support for additional case variables to the openings_and_additions.txt file
- Added support for the Tobii-Dynavox I-13 system
- Fixed bug that prevented outer arc cuts from appearing in the case and tablet regions
- Added support for outer arcs to the case_additions section as "-" shapes
- Added support for the Samsung Galaxy Tab S3 and the Tobii-Dynavox T15+
- Changed the keyguard horizontal and vertical tightness of fit options to run from -10 to 10
- Updated measurement data for the GridPad 12 and the Tobii-Dynavox I-110
- Added support for displaying where the keyguard will be split without first generating keyguard halves
- Fixed bug when upper message bar was 0 height but both the upper status bar and upper command bars were > 0 height
- Adjusted the logic to ignore "App Layout in mm" values if any "App Layout in px" value is > 0
- Moved "split keyguard" options from Special Actions and Settings to its own section
- Added the ability to simultaneously display the keyguard with the frame, removed support for 999 "cheat code"

## Version 74
- Fixed bug that prevented engraved/embossed text from working with split keyguards
- Moved case measurements from Clip-on Straps Info section to the Case Info section
- Moved "unequal side" case measurements from Clip-on Straps Info section to the Special Actions and Settings section
- Changed name of "starting height" in Raised Tabs Info section to "raised tabs starting height"
- Added the ability to add a sloped edge to the keyguard as an option for mounting in a typical screen protector with sloped edges
- Changed the names of "mini clip 1" to "mini clip" and "mini clip 2" to "micro clip"

## Version 73
- Reworked the case_addition shapes so that "-" shapes are focused entirely on removing plastic
- Removed the Accent 800 tablet and replaced it with the Accent 800-30 and Accent 800-40
- Fixed bug where older Profiles reported untouched vector input as changes to the default profile
- Added flag to indicate whether the designer is to be run locally or on Maker World
- Maker World flag allows for 2-dimensional screenshots when run locally to prevent CGAL error

## Version 72
- Added support for laser-cut text on laser-cut keyguards
- Fixed bug associated with engraving/embossing text in the case region
- Fixed bug that ignored case additions when the screen region was hidden
- Modified the program so it would be usable on the Maker World website — in "lite" form
- Inputs no longer have to be enclosed in square brackets
- A screenshot file must now be named "default.svg" in order to import into the designer
- Fixed a bug that allowed tablet openings to appear sloped when the type of keyguard is Laser-Cut

## Version 71
- Improved the dimensional information for the Grid Pad 13
- Added support for an OPTIONAL "tablet_openings" vector to the openings_and_additions.txt file
- Added an option to manually set the length of the posts in a post-mounted keyguard/frame system
- Added basic support for the Smartbox Grid Pad 10s, 15, and Touch Pad
- Fixed bug associated with sliding dovetails vertically
- Added basic support for the Surface Go 2, 3, and 4
- Fixed bug that caused render step to fail if slide-in tabs were 2 mm in length and had 0 distance between them

## Version 70
- Removed the swap camera and home button option in the Tablet section and replaced it with a rotate tablet 180 degrees option; this allows for tablets with unequal borders to be rotated without changing the standard tablet data
- Updated all tablet data to generate screen sizes based on pixel counts and pixel sizes
- Fixed a bug in setting screen area thickness smaller than keyguard thickness that produced non-manifold STL files
- Added support for keyguards without cases that need to have different corner radii in different corners
- Modified the definition of dovetails for split keyguards to support choosing a specific dovetail size and adjusting their location
- Added support for keyguard frames that go directly on a tablet without a case
- Changed the way that split keyguard frames are generated — now each half is generated independently
- Added support for setting the corner radii of a shelf independent of the corner radii of the keyguard or frame
- Removed support for recommending pre-version 66 Customizer changes in the Console pane
- Changed the behavior of setting cell heights and widths such that the value can't cause cells to overlap — a message is shown in the Console pane describing the mm and px values actually used by the designer
- Added an error message to the Console when someone uses the "other tablet" but doesn't provide sufficient data
- Fixed bug associated with splitting a keyguard frame for a portrait-oriented keyguard

## Version 69
- Fixed bug that prevented outer arcs in case_openings from properly displaying in the first layer of a Laser-Cut keyguard
- Corrected mislabeling of the keyguard thickness parameter
- Fixed bug that forced ambient light sensors to be exposed if you also select symmetric openings
- Fixed bug that caused the grid to not respond properly to edge compensation settings
- Added support for "engraving" any of the basic shapes into the underside of a keyguard to support the NovaChat 5.3
- Added support for the NovaChat 10.7 which uses a Samsung Galaxy Tab S7
- Added logic to limit the bar corner radius for thin bars
- Made some small adjustments to the dimensions of the Accent 800
- Added support for the Via Pro, Via Nano, and Via Mini
- Added ability to hide the grid area to help with setting padding values based on a screenshot
- Added support for the iPad Air M3 11 & 13 inch and for the iPad 11 (A16)
- Added support for the NovaChat 5.3
- Modified the behavior of the rridge shape so that it is anchored in the lower-left corner and introduced the crridge shape that is anchored at its center
- Modified the tor and hor variables so that they behave independently of the unit_of_measure_for_screen value
- Added support for tenths of a mm to the "mount to top of opening distance" option in the Posts section
- Added support for the TobiiDynavox I-16
- Modified the behavior of edge compensation to be measured from the edge of the keyguard rather than the edge of the screen
- Added more options to hide snap-ins for in-frame mounting of the keyguard
- Added support for tenths of a millimeter and a slider when setting the split line for split keyguards
- Fixed a bug where unequal border sizes weren't reflected in keyguards without a case

## Version 68
- Added support for rotating mini tabs and manually added slide-in tabs
- Added better handling of designs where the screen area is thinner than the keyguard
- Made the trimming of clip-on strap pedestals sensitive to edge compensation adjustments
- Added support for specifying cell height and width in pixels
- Changed the names of cell width and cell height to xx in mm; the original values are retained in Special Actions and Settings
- Fixed ridges around cells to account for cell edge slope
- When a keyguard is changed from 3D-Printed to Laser-cut the mounting method is set to No Mount if not already set to Slide-in Tabs
- Fixed bug that trimmed bumps and ridges specified in case_openings if they extended into the screen area
- Changed code so that small items like ridges in screen_openings are more likely to be seen if px is used as unit when values are mm
- Removed the "h" and "w" variables in openings_and_additions.txt because they're confusing
- Fixed bug that prevented camera and home button openings as well as ALS openings from being cut in keyguards with frames and in the keyguard frames themselves
- Updated code to enforce that keyguard frames and their keyguards are incompatible with unequal openings as well as symmetric openings
- Added greater precision (0.1 mm) to millimeter measurements that might require extra precision
- Added support for a manual circular ridge (cridge)
- Added support for a manual rectangular ridge (rridge) that is anchored in the center
- Fixed bug that prevented ALSs to be exposed if the keyguard was thicker than the screen area
- Fixed bug preventing "-" shapes from removing plastic when used with laser-cut designs

## Version 67
- Circular cuts in the openings_and_additions.txt file get their diameter from the "height" column, not the "width" column
- Fixed a bug in the generation of the first layer of a laser-cut design that made circles too large
- The user interface for grid design has changed to set the height and width of rectangular openings directly rather than indirectly via the widths of the horizontal and vertical rails; this resulted in changing the names of several options: rail slope → cell edge slope, preferred rail height → screen area thickness, and split_line → split_line_location
- Fixed a bug that had slide-in tab thickness depending on the thickness of the rails
- Changed the name of the Grid Layout section to Grid Info for consistency with other sections
- Added grid width in millimeters (gwm), grid height in millimeters (ghm), and keyguard thickness (kt) to the variables available for use in the openings_and_additions.txt file
- Fixed bug where edge compensation failed to take the cell edge slope into account when determining how much to reduce cell size
- Replaced the "add rounded corners for strength" option with a "bar corner radius option" for simplicity
- Fixed bug involving one slot for a snap-in tab responding to changes in unequal bottom of case opening

## Version 66
- Changed the default value of case_width = 220 in Clip-on Strap Info to 275 so a generated horizontal clip would look realistic
- Added support for directly choosing circular openings and moved several of the grid layout options to grid special settings
- Fixed bug that allowed the keyguard thickness of an acrylic keyguard to be other than 3.175 mm thick
- Added support for rectangular and rounded rectangular shapes that are anchored in the center
- Changed section name from "Type of Keyguard" to "Keyguard Basics" to reinforce that this is the section to start with
- Removed some unused modules to clean up the code
- Refactored the creation of a 2D image from a 3D design to avoid arbitrary lines in the SVG file that mess up the laser cut
- Fixed bug in handling svg, ridge, ttext, and btext rotation and other options in the openings_and_additions.txt file
- Added support for the iPad Mini 7 (A17 Pro)
- Fixed bug where echoes of case additions leaked through to keyguards in keyguard frames
- Fixed bug involving keyguard frames and keyguards where the preferred rail height is less than the keyguard thickness
- Moved the generate instruction out of Special Actions and Settings and into Keyguard Basics
- Added support for manual slide-in tab and clip-on strap mounts to keyguard frames

## Version 65
- Updated Accent 1400-30a data based on pixel count information from PRC
- Added support for the Accent 1000-20
- Fixed bug when there's an uneven case opening and the keyguard thickness exceeds the rail height
- Fixed bug associated with ALS locations when tablet is oriented in portrait mode
- Added support for engraving/embossing text from within the Customizer
- Exposed the default left and bottom case opening values to make it easier to determine the unequal left/bottom of case value
- Added support for a ridge that can be rotated at any angle, not just horizontal and vertical
- Added support for customization of the slope (chamfer) around the edge of the keyguard
- Added support for customization of the slope (chamfer) at the top edge of a cell (also affects the chamfer on bars)
- Added support for r/rr/c/hd cuts that don't go all the way through the keyguard by putting a number in the "other" column
- Fixed bug that prevented using home button edge slope with keyguard frames

## Version 64
- Distinguished between two different Accent 1400-30 tablets that impacts their pixel count differences

## Version 63
- Cleaned up some artifacts that appear with manual ridge arcs when the ridge thickness is set to larger than 7 mm
- Added minimal support for all 23 Samsung tablets introduced since 2020 (support doesn't include openings for cameras or buttons on the face of the tablet)
- Changed naming of Accent tablets to match what appears on the PRC website
- Added an entry for Grid Pad 11
- Fixed bugs when adding symmetric home button and camera openings
- Corrected the data for the Accent 1400-30
- Fixed bug that allowed laser-cut keyguards to have cells with non-90 degree top and bottom slopes
- Fixed bug that allowed the keyguard shelf to be thicker than the keyguard itself
- Fixed bug that allowed cell inserts to be created via laser-cutting
- Fixed bug that allowed the mini tabs for post mounting to be higher than the thickness of the keyguard

## Version 62
- Fixed how "preferred rail height" is reported when generating Customizer Settings
- Fixed bug with recurved edges of slide-in tabs with a length value less than 3 mm
- Rested horizontal and vertical ridges on the bottom of the keyguard and adjust the total height to match
- Added a ridge arc to support manual ridges around merged cells
- Added cell_width (cw), cell_height (ch), and cell corner radius (ccr) to the variables that can be used in the openings_and_additions.txt file
- Added height_of_ridge (hor) and thickness_of_ridge (tor) for use in the openings_and_additions.txt file
- Fixed the double-entry of NovaChat 8.5 in the "type of tablet" pull-down list in the Customizer
- Fixed the values for the Posts Info section when generating Customizer Settings
- Added support for the iPad Pro 11-inch (M4), iPad Pro 13-inch (M4), iPad Air 11-inch (M2), and iPad Air 13-inch (M2)
- Fixed a bug where a groove appeared in the bar region even if the associated bar was of zero height
- Fixed some bugs with the creation of posts
- Fixed the camera location on the earlier iPad Pros

## Version 61
- Belatedly added keyguard_thickness to the settings displayed when choosing to generate Customizer Settings
- Added support for horizontal and vertical alignment of ttext and btext
- Set the default preferred rail height to 4 mm to match the default keyguard thickness

## Version 60
- Added the ability to set the height of the grid region of the keyguard to one height (preferred rail height) and the rest of the keyguard to a greater height (keyguard height)
- Fixed bug in the emboss/engrave feature

## Version 59
- Added support for horizontal and vertical rail widths, compensation for tight cases to the txt files
- Added support for top/bottom/left/right padding, compensation for tight cases to the txt files
- Added support for angling the display of the keyguard at fixed angles for evaluating keyguard thickness along with screenshot
- Added support for NovaChat 8.5
- Added support for NovaChat 5.3 and 5.4
- Modified the "posts" mounting method to utilize a round post all the way across the top of the keyguard if both the status bar and the upper message bar are hidden
- Made a similar modification to the posts mounting option for a keyguard frame
- Added support for subtracting plastic from the outer edge of a keyguard like the ability to add plastic
- Fixed bug that swapped the t3 and t4 triangles
- Putting a "#" in the ID column for a screen opening, case opening, or case addition will highlight it in red in the display

## Version 58
- Fixed bug that prevented generating "first layer for SVG/DXF files" when "type of keyguard" is set to "3D-Printed"
- Ignoring the home button edge slope if add symmetric openings is set to yes
- Added support for the Amazon Fire Max 11
- Prevented symmetric camera/home button openings when using a keyguard frame

## Version 57
- Changed the default value of the mini tab height from 2 mm to 1 mm
- Fixed bug in the creation of cell inserts
- Fixed several bugs in the creation of keyguards mounted to a keyguard frame with posts
- Added support for zero-width rails
- Fixed a minor bug in the creation of posts as a mounting method

## Version 56
- Added support for adding a sloped edge to the sides of the Home Button opening to provide easier manual access and made it the default
- Cleaned up extraneous ALS instruction for iPad 10
- Added support for the TobiiDynavox I-110 (thanks Tee Jay!)
- Fixed bug associated with the size of the camera opening with laser-cut designs
- Added support for mounting posts for systems like the PRC Via Pro
- Moved edge compensation options from Grid Special Settings to Tablet Case section
- Added support for post-based mounting of the keyguard in a keyguard frame
- Added designer version number to Customizer Settings
- Added ability to expose Ambient Light Sensors (or not), exposed by default
- For visualization of the keyguard and frame together, put [999] in the "other tablet pixel sizes box and generate the keyguard frame
- Made "Shelf" an official keyguard mounting method rather than allowing it only for keyguard frames
- Added the ability to split a keyguard frame

## Version 55
- Bug fix in the generation of DXF/SVG models

## Version 54
- Added limits for the value of the app layout pixel values because it is the only way to enter values larger than 999

## Version 53
- Made the dimensions of the bars independent of any settings in the Free-form and Hybrid Keyguard Settings section
- Changed the color associated with SVG/DXF generated images so they didn't look as much like every rendered keyguard
- Widened the camera-related cuts associated with a laser-cut keyguard to account for the fact that they can't be sloped; Home Button, ALS, and cuts created in the TXT file remain unchanged
- Added logic to provide an error message if trying to create a laser-cut keyguard frame or a laser-cut keyguard that goes in a keyguard frame
- Removed the guardrails from almost all numeric inputs — gets rid of the sliders which are very difficult to use and creates a more compact UI
- Added additional checks to ensure that App Layout measurements using pixels are internally consistent

## Version 52
- Updated generate > Customizer settings to properly report on Grid Settings
- Updated variables exposed in openings_and_additions.txt to be independent of the settings in the Free-form and Hybrid Keyguard Settings section
- Removed all code associated with a "Lite" version
- Fixed bug with opening corner radius shapes
- Fixed bugs when slide in tabs and raised tabs are used along with negative tightness of fit values
- Fixed bug when clip-on straps require no pedestal

## Version 51
- Combined the screen_openings.txt, case_openings.txt, and case_additions.txt files into a single file called openings_and_additions.txt
- Eliminated the need for the als_openings.txt file by moving that information into the program
- Added ALS openings for the iPad 1, 2, 3, 5, 6 and the iPad Mini 6
- Eliminated the need for the other_tablet.txt file by adding a pair of options in the Special Actions and Settings section

## Version 50
- Sent error message to the console if a cut is invalid (e.g., rounded rectangle with oversized corner radius)
- Refactored the approach to the compensation for tight cases
- Refactored the approach to portrait orientation
- Added support for these Microsoft Surface tablets: Pro 8, Pro 9 and Go 3
- Added support for the Amazon Fire HD 10 Plus tablet
- Eliminated the "shape of opening" option and now treat all shapes as variants of a rounded-rectangle
- Reorganized the Grid Layout section into two sections to simplify access to the most common options
- Made bar corner radii dependent on whether contiguous bars are exposed
- Increased the top-end number of pixels for setting the app layout from 2000 to 3000 to support very large tablets in portrait orientation

## Version 49
- Fixed bug when generating first layer of a keyguard with slide-in tabs
- Added support for variable sloped opening edges for rounded rectangles, hotdogs and circles
- Added ability to change the slopes of the top and bottom edges of cell openings to provide added visibility into cell openings when looking at tablet at small or very large angle
- Added support for selecting rounded rectangle corners for bars for greater strength
- Small clean-up on trim to screen function
- Cleaned up implementation of edge compensation for tight cases
- Added support for iPad 10, iPad Pro 11 - 4th gen, and iPad Pro 12.9 - 6th gen

## Version 48
- Fixed bug associated with setting the slope of the bottom edge of a rectangular opening
- Added support for iPad Air 5
- Added support for non-rectangular cell inserts
- Fixed bug in specification of cell insert recess
- Added support for an externally defined new tablet

## Version 47
- Changed the default size of the case opening and the keyguard in a keyguard frame to better match an iPad 9 and make more sense when exploring the features of a keyguard frame
- Added support for rectangular magnets in raised tabs
- Fixed bug in some renderings of slide-in tabs that were weakly attached to the rest of the keyguard
- Fixed bug with slide-in tabs that may result in non-manifold renderings
- Added support for symmetrical camera and home button openings so the keyguard can easily be rotated if the tablet is rotated

## Version 46
- Added support for changing the angle of the bottom edge of rectangular cell openings to provide better visual and manual access to small cell openings
- Removed reference to "wall" in .txt files because it is no longer supported
- Moved most variable calculations from the .txt files to the designer

## Version 45
- Added support to allow horizontal tabs to be different in length from vertical tabs
- Fixed bug to make the tablet coordinate system sensitive to the unequal case opening settings
- Fixed bug in "cut_case_openings" subroutine that was missing a second argument
- Refactored design to make screen elements and tablet elements insensitive to changes in unequal case opening settings
- Removed protection if manually placed clip-on strap pedestals extend into the screen
- Now able to add raised tabs and clip-on strap mounts to a keyguard frame
- The keyguard frame customization UI has been redesigned
- Reduced the lower limit for the length of slide-in tabs and shelf depth
- Keyguard tightness of fit is now a general value and not just tied to keyguard frame systems
- Refactored the edge compensation code
- Changed the extension of .info files to .txt for compatibility with Printables.com

## Version 44
- Added support for tablet openings (at this time just ASL sensor openings) by introducing a new .info file
- Expanded the camera opening 2.5 mm wider for iPad 7/8/9 to accommodate the ASL sensor in gen 7 and 8
- Reduced camera angle by 5 degrees
- Widened option for raised-tabs to 60 mm
- Modified raised tabs code to better support tabs with only a ramp portion and no flat portion
- Added support for controlling the angle of the ramp portion of the raised tab
- Replaced the two GridPad Fujitsu tablet types with a single GridPad 12
- Added support for snap-in attachments to keyguard frames

## Version 43
- Fixed bug that didn't show slide in tabs when keyguard was split
- Added pixel and millimeter measures directly to info files for use in placing openings and additions
- Added support for inputting app layout measurements directly in pixels for greater accuracy
- Removed bar size measurements from the padding_and_bar_size.xlsx file and changed its name to padding_size.xlsx

## Version 42
- Fixed and modified the behavior of the slide-in tab case additions to disconnect them from the Customizer pane
- Fixed a problem with manually located clip-on strap pedestals
- Fixed a problem with crescent moon case additions
- Generalized the concept of a "Braille insert" to be a generic "cell insert" — just no Braille text and no opening to create a "cell cover"
- Added support to cut out case-opening region of the keyguard to print case-additions separately
- Added support for a DIY "screen protector" or a keyguard "frame" that allows for "friction-fitting" the keyguard
- Widened all camera opening diameters by at least 1.5 mm to make keyguard placement easier

## Version 41
- screen_openings.info is now ignored if the tablet type is "blank"; extended functionality associated with "Braille inserts"
- Added "trim_to_rectangle_lower_left" and "trim_to_rectangle_upper_right" back to "Special Actions and Settings" section
- Setting rows and/or columns to 0 will fill in all grid cuts/openings in a grid-based keyguard
- Added support for the Grid Pad 13
- Added the ability to engrave or emboss text and control the depth of the engraving/embossing using the "corner radius" field
- Added the ability to put slide-in tabs along the long edge of the keyguard

## Version 40
- Removed "trim_to_rectangle_lower_left" and "trim_to_rectangle_upper_right" from "Special Actions and Settings" section because they weren't working predictably (code was kept in place and commented out in case it becomes useful again)
- Added support for "Braille inserts"

## Version 39
- Added support for the iPad Pro 12.9-inch 5th Generation, iPad Mini 6th Generation, iPad 9th Generation, iPad Pro 11-inch 2nd Generation and iPad Pro 11-inch 3rd Generation

## Version 38
- Added support for the Accent 800
- Fixed options to add compensation for tight cases to use case opening size rather than screen size

## Version 37
- Moved the home button location further from the edge of the screen and increased the height and width of the home button for the Accent 1000
- Fixed a bug associated with circular openings and cell ridges when changing rail widths
- Added support for the Fujitsu Stylistic 616 which is exactly like the Fujitsu Stylistic 665 and associated both with the GridPad
- Fixed bug that prevented height/width compensation from working with unequal left/bottom case openings
- Added support for adding height/width compensation to one side of the keyguard at a time
- Added a virtual tablet called "blank" that can be used to specify an arbitrary-sized keyguard — largely for laser-cutting
- Changed labels for "unit of measure" and "starting corner for measurements" to reinforce that they only apply to screen openings
- Added option to ignore Laser-Cutting best practices when creating a laser-cut keyguard
- Added ability to trim keyguard to an arbitrary rectangle by specifying the lower left and upper right coordinates relative to the lower left corner of the case opening
- Added the ability to use a large rectangle or rounded rectangle as an overall case addition
- Added temporary support for the Chat Fusion 10 from PRC/Saltillo, need verification of screen dimensions and camera/home button data
- Changed the x,y anchor point location for manual clip-on strap pedestals
- Fixed bug where engraved SVG images wouldn't rotate
- Added the ability to control the depth of an engraved svg image

## Version 36
- Fixed bug that allowed you to choose a mounting method other than slide-in tabs and no mount for laser-cut keyguards
- Fixed bug that put a chamfer on outer arcs when type of keyguard is Laser-Cut
- Added support for displaying an SVG version of a screenshot below the keyguard
- Changed rules for shape of opening in laser cut keyguards to allow for circles and rounded rectangles with larger corner radii
- Changed rules to allow for SVG generation of first layer of 3D-Printed type of keyguard — used when testing fit of keyguard to screenshot

## Version 35
- Enlarged the opening for the home button in the Accent 1000 to make it easier to reach
- Added support for generating SVG/DXF files for laser-cutting a keyguard
- Limited slide-in tab length to 10 mm rather than 20 mm and set the minimum to 4 mm (exactly 3.175 mm for a laser-cut keyguard)

## Version 34
- Fixed bug in vridgef and hridge features
- Added support for ridges around cells
- Removed support for walls in screen/case openings.info files

## Version 33
- Added support for Apple iPad models: iPad 8th generation, iPad Pro 12.9-inch 4th Generation, and iPad Air 4
- Fixed home button location and widened the camera opening for the iPad Pro 12.9-inch 3rd Generation
- Fixed bug in "swap camera and home button" when home button is not located on the face of the tablet
- Turned off creation of camera opening and home button opening if tablet is a system that requires a case

## Version 32
- Added support for Dynavox Indi
- Added support for engraved and embossed SVG images

## Version 31
- Added support for Amazon Fire HD 8 (10th generation)
- Added support for the Accent 1000, the Dynavox 1-12+, and updated camera/home button info for NovaChat 8
- Changed camera and home button locations to be measured from the edge of the screen rather than the edge of the tablet
- Added support for cutting out the entire screen area — primarily to support validating dimensions for new tablets
- Fixed bug that improperly calculated trimming of towers for clips
- Refactored code associated with unequal case opening dimensions
- Added support for tablets where the screen doesn't sit exactly in the middle of the glass

## Version 30
- Added clip-on strap mounting pedestals and slide-in tabs to list of items that can be added to a keyguard in the case_additions.info file — to make it possible to have pedestals and tabs outside of the normal keyguard region and into the case_additions regions
- Added support for two different "mini" clips — clips that don't wrap around to the underside of the tablet/case so that the clip won't interfere with the tablet mount
- Extended the spur of the clip an additional mm to better engage the slot in the pedestal
- Changed the width of the slots in clips to be a function of the clip width
- Added support for independently setting the widths of horizontal and vertical clips
- Fixed a bug with rounded-rectangle case additions when the corner radius is 0
- Fixed several bugs associated with creating cell covers

## Version 29
- Extended tablet data to support non-iPad-style tablets by allowing for cameras and home buttons to be located on the long edge of the tablet and to have non-circular shapes
- Added support for clip-on straps to attach to long edge of keyguard, short edge, or both

## Version 28
- Added support for independent widths for horizontal and vertical rails
- Added support for the Accent 1400 (AC14-20 & AC14-30) system
- Added support for systems (like the Accent) for which there is no tablet sizing information
- Added support for non-rectangular perimeters
- Added support for creating both loose and tight dovetail joints

## Version 27
- Added support for Surface Pro 7 and Surface Pro X
- Added support for negative padding values
- Added support for dovetail joints, for a more reliable joint, when splitting a keyguard to print on a smaller printer

## Version 26
- Changed name of Surface Pro 2017 to Surface Pro 5
- Added support for the Fujitsu Stylistic Q665 (used in the Grid Pad 11 system)
- Added check for a zero mm/px corner radius used with a cut for a rounded rectangle and changes shape to a rectangle
- Fixed bugs associated with adding height and width compensation for tight cases
- Fixed bugs associated with trimming the keyguard to the size of the screen
- Fixed code so a zero width wall wouldn't appear between the message and command bar if both are exposed
- Modified outer arcs so that their chamfers would match the chamfers of other shapes in size
- Changed option for "slide_in_tab_thickness" to "preferred_slide_in_tab_thickness" and set actual thickness of tab to depend on rail height minus outer chamfer

## Version 25
- Added support for NovaChat 5 and 8
- Changed dimensions for NovaChat 10 based on feedback from Saltillo
- Added support for all Microsoft Surface tablets
- Fixed bugs with trim to screen and height and width compensation for tight cases

## Version 24
- Added support for the iPad 7th generation and iPad Mini 5
- Changed all iPad data to use calculated screen size measurements rather than values of Active Area from Apple
- Added support for bold, italic, and bold-italic font styles to top and bottom text

## Version 23
- Allowed raised tabs as thin as 1 mm
- Accounted for thin walls when using clip-on straps
- Added support for the NOVAchat 12

## Version 22
- Added number of horizontal pixels to the data for each tablet to properly support portrait mode for free-form and hybrid tablets
- Fixed several bugs associated with creating portrait free-form and hybrid tablets

## Version 21
- Fixed bug involving clip-on straps and split keyguards
- Fixed bug where cut for vertical clip-on strap (no case) was a different depth than the horizontal strap cuts
- Updated pixel sizes of 0.960 mm/pixel to a more accurate value of 0.962 mm/pixel
- Extended the upper bound for added thickness for tight cases from 15 mm to 20 mm

## Version 20
- Added support for the iPad Air 3 and the Surface Pro 4

## Version 19
- Changed upper limits on command and message bars from 25 mm to 40 mm to support large tablets
- Fixed bug that was exposed when adding height and width compensation to the keyguard for tight fitting cases with very large corner radii
- Made all radii, including those on the outer corners of the keyguard sensitive to the value of "smoothness_of_circles_and_arcs"
- Fixed a bug that clipped the underside of a clip-on pedestal when it is adjacent to a bar

## Version 18
- Added support for splitting the keyguard into two halves for printing on smaller 3D printers
- Put small chamfer at the top edge of all openings including the home button opening (only visible with large edge slopes like 90 degrees)
- Separated circle from hotdog when specifying screen and case openings
- Added minimal error checking for data in screen_openings.info and case_openings.info
- Fixed bug when placing additions from case_openings.info
- Moved pedestals for clip-on straps inward slightly to account for chamfer on the outside edge of keyguard
- Fixed bug that produced a static width for the vertical clip-on strap slots

## Version 17
- Changed code that creates rounded corner slide-in tabs to use the offset() command because original code was confusing the Thingiverse Customizer
- Fixed bug that prevented adding bumps, ridges and walls in the case_openings.info file
- Added acknowledgements for all those who helped bring keyguard.scad to life

## Version 16
- Changed code to use offset() command to create rounded corners rather than cutting the corners
- Added a small chamfer to the top edge of the keyguard to reduce the chance of injury
- Changed code to add case and screen cuts "after" adding compensation for tight cases
- Added support for the NOVAchat 10.5 (does not support exposing the camera)
- Changed filename extension of case_cuts and screen_cuts files from .scad to .info to reduce confusion about what is the main OpenSCAD program

## Version 15
- Added support for Nova Chat 10 (does not support exposing the camera)
- Cleaned up the logic around when to cut for home and camera to account for lack of a home button or camera on the face of the tablet
- Added support for additive features like bumps, walls and ridges
- Fixed bug with height and width compensation for tight cases
- Added support for using clip-on straps with cases
- Added support for printing clips
- Added support for hiding and exposing the status bar at the top of the screen

## Version 14
- Added option to control the number of facets used in circles and arcs (original value was 360; default is now 40, which should greatly improve rendering times and eliminate issues for laptops with limited memory)
- Separated the tablet data from the statement that selects the data to use with the intent of making it easier to update and change the data in Excel
- Migrated from using Apple's statement of "active area" dimension to calculating the size of the screen based on number of pixels and pixel size — active area dimensions seemed to overestimate the size of the screen
- Added the ability to engrave text on the bottom of the keyguard
- Added support for a separate data file to hold cut information that sits outside of the screen area, will always be measured in millimeters and will always be measured from the lower left corner of the case opening

## Version 13
- Added support for text engraving

## Version 12
- Extended the upper end of the padding options to 100 mm after seeing a GoTalk Now 2-button layout
- Minor corrections to a couple of iPad Air 2 measurements
- Added support for swapping the camera/home button sides
- Added support for sloped sides on outer arcs

## Version 11
- Added support for iPad 6th Generation, iPad Pro 11-inch, and iPad Pro 12.9 inch 3rd Generation
- Added ability to offset the screen from one side of the case toward the other
- Fixed bug that caused rounded case corners not to appear in portrait mode
- Added ability to create outside corners on hybrid and freeform keyguards
- Added ability to change the width of slide-in and raised tabs and their relative location (changed the meaning of "width" as well)

## Version 10
- Reduced some code complexity by using the hull() command on hot dogs and rounded rectangles
- Removed options to compensate for height and width shrinkage, upon testing they are too simplistic and keyguards don't do well with annealing anyway
- Changed "raised tab thickness" to "preferred raised tab thickness" because the raised tab can't be thicker than the keyguard or it won't slice properly

## Version 9
- Added support for rounding the corners of the keyguards, when they are placed in a case, to accommodate cases that have rounded corners on their openings
- Combined functionality for both grid-based and free-form keyguards into a single designer
- Can now create cell openings that are rounded-rectangles
- Can limit the borders of a keyguard to the size of the screen for testing layouts

## Version 8
- Reduced the maximum slide-in tab width from 30 mm to 10 mm
- Added the ability to merge circular cells horizontally and to merge both rectangular and circular cells vertically

## Version 7
- Moved padding options to Grid Layout section of the user interface to clarify that these affect only the grid region of the screen
- Changed the width of the right border of the iPad 5th generation tablet to match width of the left border
- Made some variable value changes so that it is easier to see the choices selected in the Thingiverse Customizer
- Changed cover_home_button and cover_camera to expose_home_button and expose_camera because the original options were confusing

## Version 6
- Added control over the slope of the edges of a message/command bar

## Version 5
- Can print out a plug for one of the cells in the keyguard by choosing "cell cover" in the Special Actions and Settings > generate pull-down
- Can add a fudge factor to the height and width of the tablet to accommodate filaments that shrink slightly when printing
- Can add padding around the screen to make the keyguard stronger without affecting the grid and bars to account for cases that go right up to the edge of the screen

## Version 4
- Added support for circular cut-outs and the option to specify the shape of the cut-outs
- Added support for covering one or more cells
- Added support for merging a cell cut-out and the next cell cut-out

## Version 3
- Rewritten to better support portrait mode and to use cuts to create openings to the screen surface rather than defining rails
- Fixed bug in where padding appeared — put it around the grid rather than around the screen
- Increased the depth of Velcro cut-outs to 3 mm, which roughly translates to 2 mm when printed
- Cut for home button is now made at 90 degrees to not encroach on the grid on tablets with narrow borders

## Version 2
- Added support for clip-on straps as a mounting method
