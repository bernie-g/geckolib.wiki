# Bedrock vs Geckolib Animation
Occasionally you may run into issues with GeckoLib not playing animations. Before submitting an issue, please read through this page first.

## Animation isn't playing

Check the console for logs, make sure GeckoLib is able to find the path to your animation file and the animation name's you are specifying are *exactly* what they are in the json file. Additionally, make sure you actually registered your AnimationController in `registerAnimationControllers`. Put a breakpoint in your AnimationPredicate and make sure it's actually being run. 

## Animation is using Bedrock features

It is also possible the animations were done in a Bedrock project which it is likely using Catmullrom, Pre, or Post features of Bedrock. You can fix this exporting the animations file, deleting it in BB, and then opening the animations file and changing:

```json
"post": {
 "vector": [-10, 0, 0]
},
"lerp_mode": "catmullrom"
```
to 
```json
"vector": [-10, 0, 0]
```

then reimporting the animations file to the Geckolib project.

You can see what all animations types that Geckolib supports compared to Bedrock [HERE](https://docs.google.com/spreadsheets/d/1EsbHSsz3LyGnd9Hq7958VBZGla5PexLkQbxNPFG8KXM/view#gid=0)