
# Unity Occlusion Culling GitHub Wiki


## Home
Edited this page today · 1 revision

### Pages
- Home
- Introduction
- Occlusion Culling explained
- Unity Occlusion Culling
- Static Batching
- Dynamic Occlusion Culling
- Occlusion Culling Settings
- Testing
- Testing Tools
- Results
- Conclusion
- Resources

## Introduction
Occlusion culling is an optimization technique that prevents Unity from rendering GameObjects hidden from view by other objects. While Cameras already perform frustum culling to exclude Renderers outside their view, occlusion culling eliminates the additional rendering operations for those obscured by nearer objects. This saves both CPU and GPU time, especially in GPU-bound projects with overdraw.

Occlusion culling works best in Scenes with well-defined, small areas separated by solid GameObjects, such as rooms connected by corridors. Unity's built-in occlusion culling requires sufficient memory and is unsuitable for projects generating Scene geometry at runtime.

The process involves baking data in the Unity Editor to determine a Camera's visibility at runtime. Unity divides the Scene into cells, generates visibility data, and merges cells to reduce data size. Cameras perform both frustum and occlusion culling when enabled. Unity utilizes the Umbra library for occlusion culling.

In this article, we will explore various scenarios to evaluate the effectiveness of occlusion culling and its impact on performance optimization.


## Unity Culling explained

Occlusion Culling is a technique used in computer graphics to optimize rendering by removing objects that are not visible to the camera. This can significantly improve performance by reducing the number of draw calls and the amount of geometry that needs to be processed by the GPU.



## Unity Frustum Culling

Frustum culling, on the other hand, removes objects that are outside the camera's field of view, meaning they are not visible on screen. It does not consider whether an object is hidden by other objects.


## Unity Occlusion Culling

Occlusion culling removes objects that are hidden behind other objects, which helps save resources by not rendering these hidden objects. Unity uses a component called Umbra to handle occlusion culling. In the editor, Umbra processes the game scene and creates a simplified version that helps determine what should be visible during gameplay. At runtime, Umbra uses this simplified version to test if objects should be visible or not. This process is conservative, ensuring that objects are never incorrectly considered invisible, although sometimes objects might be thought to be visible when they aren't.


## Occlusion Culling Settings

To balance the trade-offs between accuracy, processing time, and data size for occlusion culling, you can adjust a few parameters. These include the smallest hole (how detailed the input is), smallest occluder (how detailed the output is), and backface threshold (optimization for the amount of data). Tweaking these parameters helps achieve the best results for occlusion culling in different game scenarios.


## Testing
In order to thoroughly assess the performance of occlusion culling, we conducted a series of tests across three distinct scenarios. Each scenario was designed to represent a different type of game environment, and data was collected every 0.5 seconds using Unity. The collected data included cumulative frame count, FPS (running average of 10 frames), visible triangle count on screen, and time.

**Scenario 1 (S1):** Indoors with large walls and many objects. The camera followed a fixed path.

**Scenario 2 (S2):** Outdoors and surrounded by objects. The camera followed a fixed path.

**Scenario 3 (S3):** Outdoors with objects all in front of the camera. The camera panned out to reveal more objects while following a fixed path.

Data was collected every 0.5 seconds from Unity, which included cumulative frame count, FPS (running average of 10 frames), triangle count visible on screen, and time. Each scenario had various tests with occlusion culling enabled and disabled.

For S1 and S2, there were eight tests in total, which can be divided into four pairs. Each pair had one test with occlusion culling enabled and the other with occlusion culling disabled:

1. No objects, just occluders (to set a base reference)
2. Low-poly objects (cube with 12 triangles)
3. Medium-poly objects (Unity Sphere with 768 triangles)
4. High-poly objects (Blender monkey model with 3936 triangles)

Scenario 3, however, only includes tests 2 and 3. The results of these tests will help us gain a better understanding of the effectiveness of occlusion culling in various game environments and situations.



## Results
**S1 Test 1:**
We can see that the poly count has almost no impact on the FPS. This is because of the limited number of objects. The proformance bottleneck is somewhere else in the pipeline. 
![S1_T1](https://github.com/Yeetus51/OcclusionCullingTest/blob/main/S1_T1.png)


**S1 Test 1:**
We can see that the poly count has almost no impact on the FPS. This is because of the limited number of objects. The proformance bottleneck is somewhere else in the pipeline. 
![S1_T1](https://github.com/Yeetus51/OcclusionCullingTest/blob/main/S1_T1.png)


**S1 Test 1:**
We can see that the poly count has almost no impact on the FPS. This is because of the limited number of objects. The proformance bottleneck is somewhere else in the pipeline. 
![S1_T1](https://github.com/Yeetus51/OcclusionCullingTest/blob/main/S1_T1.png)


**S1 Test 1:**
We can see that the poly count has almost no impact on the FPS. This is because of the limited number of objects. The proformance bottleneck is somewhere else in the pipeline. 
![S1_T1](https://github.com/Yeetus51/OcclusionCullingTest/blob/main/S1_T1.png)





## Conclusion

Occlusion Culling is a powerful optimization technique that can greatly improve performance in your Unity projects. By understanding and implementing Occlusion Culling, you can create visually stunning experiences
