Drive Team Selections

* Left or Right (we are going to concentrate on starting from the left, add right support later)
* Mode
   * Switch - Always go for the switch
      * Position robot directly inline with switch on correct side
      * cross in front of switch, if not on our side
      * Expects alliance robots to be on the outside edges to avoid interference
   * Scale - Always go for the scale
      * Position Robot on far left/right side
      * cross behind switch, if not on our side
      * Expects alliance robots to not be beyond switch
   * Points - Go for closest scoring option
      * Position Robot directly inline with switch on correct side
      * If neither switch/scale are on its side, will cross behind switch to go to scale (assumes alliance partner will get far side scale)
      * More complicated path options, needs good write up for alliance expectations

Auto detects red/blue alliance and adjusts if necessary (not sure adjustments will be necessary)

Stretch Goal - Second Power Cube
* Switch
   * After going to switch
   * get second power cube from corner
   * head for scale
* Scale
   * After scale
   * Collect power cube, nearest switch corner
   * If same side switch, deposit in switch
   * if far side switch, deposit in scale
* Points
   * Follow switch/scale rules depending upon which options was selected by initial logic