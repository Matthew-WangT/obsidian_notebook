# Pipeline
1. add 8 points,  test stand phase
2. add toe contact, test
3. add torso, test
# Step 1 - find out the struct
- `ModelSetting`:  config contact frames(3 or 6 Dof)
- use `modeNumber2StanceLeg` function trans mode to `contactflag`,used in
	- humanoid Controller
	- humanoid Visualizer
	- state estimate
	- #SwingTrajectoryPlanner: modeSequence->contactflagsStocks
	- SwitchedModelReferenceManager
	- WbcBase:  count contact number, and build tasks
		- formulateNoContactMotionTask
		- formulateFrictionConeTask
		- formulateSwingLegTask
- `stanceLeg2ModeNumber`:formulateFrictionConeTask
	- For legged-robot, order the vector as binary code. So the code of humanoid below is error
```cpp
inline size_t stanceLeg2ModeNumber(const contact_flag_t& stanceLegs) {
return static_cast<size_t>(stanceLegs[0]) + 2 * static_cast<size_t>(stanceLegs[3]);
}
```
## #SwingTrajectoryPlanner
- modeSequence->contactflagsStocks->start and end time idx of per leg->generate feetHeightTrajectories:
	- scaling to 0-1.0
	- build node（time+pos_z+vel_z）
	- midHeight=maxHeight+scaling\*swingHeight
	- fly: liftOff+touchDown(CubicSpline::Node)+midHeight->feetHeightTrajectories
	- stance: liftOff+touchDown(CubicSpline::Node)+liftOffHeight->feetHeightTrajectories
事实上，这里有3个关于update函数的重载，计算了每条腿stance->fly->stance的3次样条曲线的node序列。