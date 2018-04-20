See also RJS's first attempt at [[UseCaseImplementations|UseCaseImplementations]]

***Science Driven***

**1. Can I track the comet tail at 10 comet radii from the nucleus (in a time-dependent direction)?**
  * _Desired Results_
    * Tracking a position that is a given physics distance trailing the nucleus
  * _Why is it desirable_
    * To study the spectral variation of the coma/tail (with long slit spectrograph)
  * _Constraints_:
    * The angular separation/"position angle" vary rapidly when it is close to the Earth (geometric effect) and the Sun (change of tail direction)
    * Require good (or constantly updating) knowledge on the physical distance, size and orbit of the comet

**2. Can I have [source position] centred on pixel (x, y)?**
  * _Desired Results_
    * A series of acquisition images taken to align the telescope perfectly to single pixel precision
  * _Why is it desirable_
    * Allow the understanding of instrumental noise down to pixel-level, which can be useful for precise relative photometry
  * _Constraints_:
    * If it is not always achievable, it wastes a lot of acquisition time
    * rotation angle of the telescope

**3. Can I have the image taken defocused?**
  * _Desired Results_
    * Having images taken slightly out of focus.
  * _Why is it desirable_
    * Defocused observations are standard in transit observations of exoplanets in order to avoid saturation and maximise photometric precision
  * _Constraints_:
    * How defocused does an observer need?

**4. Can I coordinate simultaneous observations with other telescopes?**
  * _Desired Results_
    * Coordinated observations with other telescope facilities.
  * _Why is it desirable_
    * For simultaneous observation of multi-wavelength seconds to minutes scale variation (e.g. Astroseismology, exoplanet atmospheric system)
  * _Constraints_:
    * 

**5. Can I track the Sun/Lagrange point objects/man-made objects/NEOs/satellites of solar system objects?**
  * _Desired Results_
    * Non-sidereal tracking in any given rate and direction are possible.
  * _Why is it desirable_
    * This is necessary to study targets in the terrestrial neighbourhood.
  * _Constraints_:
    * 

**6. (Imaging only) Can the telescope decide the most optimal tessellation for mosaic imaging?**
  * _Desired Results_
    * Return an imaged area with close to 100% fill factor
  * _Why is it desirable_
    * Imperfect fill factor on the focal plan lead to loss of science data, a "perfect" knowledge of the instrument condition is needed to produce a complete mosaic.
  * _Constraints_:
    * 

**7. Can it slew to any named object?**
  * _Desired Results_
    * Named object resolver would be available (probably at a higher level program?)
  * _Why is it desirable_
    * 
  * _Constraints_:
    * 

**8. Can I supply my own user-defined co-ordinate system**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * An observer can define their coordinate system with the 'equator' aligning with a tidal stream
    * Easy to repeat observations performed on e.g. SDSS
    * B1950, J2050 system?
  * _Constraints_:
    * 

**9. I want to measure the parallax of a number of objects.**
  * _Desired Results_
    * Decide what is the maximum parallactic factor the telescope can offer, which is of particular importance to relatively southern objects
    * Decide when to take the exposure such that the maximum parallactic factor is at least, say, 0.75
    * Higher chance to be scheduled on the days with the parallactic factor close to 1.0
  * _Why is it desirable_
    * Ground-based telescope will outperform Gaia below V~19-20 (depending on spectral type)
    * Surveys by LSST and Pan-STARRS have blind spots where the maximum parallactic factors of some objects can be smaller than 0.5 due to other science requirement and weather
  * _Constraints_:
    * It requires multi-semester observations (ideally spanning over 1.5 years)
    * Require very good seeing
    * High orders field corrections for accurate relative astrometry

**. ...?**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * 
  * _Constraints_:
    * 

**10. I want to offset the telescope in the XY coordinate system of my instrument.**

**11. I want to offset the telescope in the RA/DEC coordinate system.**

**12. I want to offset the telescope in the ALT/AZ coordinate system.**

**13. How long until I hit an axis limit?**

**14. Should I unwrap a limit when a slew is requested?**

**15. I have two auto guiders.  Can I improve my auto guiding (e.g. by correcting rotator errors?)**

**16. I have a tip-tilt secondary mirror.  How do I use it?**

**17. To acquire an IR only target, I want to use the autoguider to acquire on a nearby visible target
and then do an offset to put the IR target at a position on the instrument (not autoguider) focal plane.**

**18.  How do I get out of an axis limit?**

**19.  How do I acquire pointing model data?**  

**20.  There has been an earthquake.  Do I have to do a whole new pointing model or is there a simpler calibration I can do?**

**21. To acquire a faint target, I want to point the instrument to a nearby bright target and then do a blind offset**

**22.  I want to offset the telescope in the instrument XY focal plane while maintaining auto guiding.**



***Engineering Driven***

**1. (Imaging only) Is there a drift scan mode (in any direction? at varying rate?)?**
  * _Desired Results_
    * Allow drift scanning in any requested direction
  * _Why is it desirable_
    * Test the tracking stability
  * _Constraints_:
    * 

**2. The autoguider is not working, is the telescope blind pointing + blind tracking good enough for short exposures?**
  * _Desired Results_
    * Allow job allocation when the autoguider is down
  * _Why is it desirable_
    * Maximise telescope "up" time
  * _Constraints_:
    * Extra iterations in setting up the pointing model during twilight(?)

**3. Do you accept visitor instruments (Coronographer, MOS, Lucky Imaging? etc..)?**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * 
  * _Constraints_:
    * 

**4. (During day time) can I re-run the operations on a specified night?**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * Diagnosis of an unknown source of error, which may be identified by a (different) staff on site
    * Testing the stability of the system
    * As a dummy run after bug fixes
  * _Constraints_:
    * Is a full run necessary?

**5. Is it possible to use reduced accuracy in certain aspect (mostly higher order correction terms)?**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * Computation of all correction terms is limited by the computing power available at the telescope
  * _Constraints_:
    *

**6. Is it portable to a Coelostat telescope (or other special purpose telescope e.g. Large Zenith Telescope)?**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * 
  * _Constraints_:
    * 



***Integration with Scheduler and Archive***

**1. An observer collected all the required data with an hour to spare. Can the telescope enter service mode that collects data for the previously failed observation (or other known timed event, e.g. occultation, transit, asteroid/dwarf planets)**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * 
  * _Constraints_:
    * 

**2. (Imaging only) The field of view can cover another interesting object, is it possible to prompt the observer requesting to move the pointing slightly off the target to include the second target for legacy science?**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * 
  * _Constraints_:
    * 

**3. Prompt the observer if objects within a certain radius (e.g. 5 arcminutes) were observed in the past.**
  * _Desired Results_
    * 
  * _Why is it desirable_
    * 
  * _Constraints_:
    * 

**4. Support Astronomer should be able to add new avoidance zone easily for certain instrument, for example, stray light is particularly bad when it is 80-100 degrees from the Moon, fire escape light etc.