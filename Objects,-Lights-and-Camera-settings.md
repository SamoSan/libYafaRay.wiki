<p><strong>Table of Contents:</strong></p>
<ul>
<li><a href="#Object,%20Lights,%20and%20Camera%20settings">Object, Lights, and Camera settings introduction.</a></li>
<li><a href="#Meshlight">Object (meshlight).</a></li>
<li><a href="#Lights">Lights.</a>
<blockquote>
<li><a href="#Point%20and%20Sphere">Point and Sphere.</a></li>
<li><a href="#Directional%20and%20Sun">Directional and Sun.</a></li>
<li><a href="#Area">Area.</a></li>
<li><a href="#Spot">Spot</a></li>
</blockquote>
</li>
<li><a href="#Camera%20settings">Camera settings.</a><br/>
<blockquote>
<li><a href="#Architect">Architect / DOF.</a></li>
<li><a href="#Angular">Angular.</a></li>
<li><a href="#Orthogonal">Orthogonal.</a></li>
<li><a href="#Perspective">Perspective / DOF.</a></li>
</blockquote>
</li>
</ul>
</td>
</tr>
</tbody>
</table>

<h2><a name="Object, Lights, and Camera settings"></a>Object, Lights, and Camera settings.</h2>

<img width="335" height="174" alt="imagen" src="https://github.com/user-attachments/assets/a0a415ec-3161-446b-88de-7664f6a2a48d" />

<p>In general, settings under these three section of the YafaRay UI are used to give specific YafaRay properties to meshes, light sources and cameras in the Blender 3D scene. The general workflow is:</p>
<ol>
<li>Create or select an existing object (mesh, light or camera) in the 3D scene.</li>
<li>Give it YafaRay specific settings using the YafaRay UI.</li>
</ol>
<h3><a name="Meshlight"></a>Object (meshlight).</h3>

<p>With this feature, a whole mesh in the 3D scene can act as an area light source. The soft shadows produced by area lights need to be sampled several times and then interpolated to reduce noise. This type of light takes more time to render in contrast with point light types such as spot and point.</p>
<p>First of all, you must select the mesh you want it to act as a light source. Then you must enable <var>Object</var> data panel. Finally you must activate the <var>Enable Meshlight</var> button in the <em>YafaRay Object Properties</em> secion. To change the light color, just click on the rectangle next to Meshlight color to open a Color Picker.</p>
<p>
<img width="316" height="169" alt="imagen" src="https://github.com/user-attachments/assets/f02ebaa4-cddc-47cd-9c50-690de1fa1acb" />
</p>
<ul>
<li><var>Meshlight color</var> rectangle: opens a Color Picker.</li>
<li><var>Power</var>: intensity multiplier for meshlight color.</li>
<li><var>Double Sided</var>: considers both sides of every face as area light.</li>
<li><var>Samples</var>: defines the amount of samples taken to calculate the soft shadows. The more samples, the less noisy the shadows but the longer it will take to render. The total amount of light sampling depends as well on the anti-aliasing settings, as explained in <a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide)">this section</a>.</li>
</ul>
<p>
<img width="375" height="375" alt="imagen" src="https://github.com/user-attachments/assets/6f4979ff-4f8d-456d-a6b0-cdb0dd447827" />
</p>
<p>Example of Meshlights, rendered with Bidirectional.</p>
<table border="0">
<tbody>
<tr>
<td style="background-color: #dcdcdc;" colspan="2">
<p>Related articles:</p>
<ul>
<li><a href="[/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass)">First anti-aliasing pass.</a></li>
<li><a href="[/web/20191114193022/http://www.yafaray.org/documentation/userguide/material#glossysampling](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/material#glossysampling)">Glossy reflection sampling.</a></li>
</ul>
<p>Other area light types:<br/>
<ul>
<li><a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Point%20and%20Sphere](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Point%20and%20Sphere)">Spherelight.</a></li>
<li><a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Area](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Area)">Arealight.</a></li>
</ul>
</p></td>
</tr>
</tbody>
</table>
<h3><a name="Lights"></a>Lights.</h3>
<p>Lights settings are now fully controlled by the YafaRay UI. The general workflow is creating or selecting a light in the 3D viewport and then editing its properties using the <em>Lamp</em> data section. Users can edit lamp type, color, power, shadows sampling, geometry, etc. It is worth rememberting that lighting power is in fact a product of a couple of settings<var>, Color</var> and <var>Power</var>, available for every light type.</p>
<p>
<img width="334" height="272" alt="imagen" src="https://github.com/user-attachments/assets/a4266715-44b3-4789-9ba5-9e71ee32f3e6" />
</p>
<h4><a name="Point and Sphere"></a>Point and Sphere.</h4>
<p>In YafaRay there are two options to reproduce omnidirectional lighting which are Point and Sphere. A Point light is a typical omni directional point light source as in Blender Internal with hard shadows, while a Sphere light is a spherical area light source which can produce soft shadows.</p>
<p>The <var>Sphere</var> light settings are:</p>
<p>
<img width="335" height="224" alt="imagen" src="https://github.com/user-attachments/assets/839625e5-4ec1-49fa-9d11-d3f34369e664" />
</p>
<ul>
<li><var>Light color</var> rectangle: opens a Color Picker.</li>
<li><var>Power</var>: intensity multiplier for light color.</li>
<li><var>Radius</var>: sets the radius of the Sphere light in Blender units.</li>
<li><var>Create and show geometry</var>: area light gets rendered visibly.</li>
<li><var>Samples</var>: defines the amount of samples taken to calculate the soft shadows. The more samples, the less noisy the shadows but the longer it will take to render. The total amount of light sampling depends as well on the anti-aliasing settings, as explained in <a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide)">this section</a>.</li>
</ul>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td>

<img width="375" height="375" alt="imagen" src="https://github.com/user-attachments/assets/9cc53a46-fb6a-4054-8ddd-cea8f1cc7da5" />

</td>
<td>
<img width="375" height="375" alt="imagen" src="https://github.com/user-attachments/assets/0f8b6a88-5826-403d-9728-e825eb3d25d3" />

</td>
</tr>
<tr>
<td colspan="2">Comparison between point light (left) and spherelight (right). Notice the different shadows.</td>
</tr>
<tr>
<td style="background-color: #dcdcdc;" colspan="2">
<p>Related articles:</p>
<ul>
<li><a href="[/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass)">First anti-aliasing pass.</a></li>
<li><a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/material#glossysampling](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/material#glossysampling)">Glossy reflection sampling.</a></li>
</ul>
<p>Other area light types:
<ul>
<li><a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Area](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Area)">Arealight.</a></li>
<li><a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Meshlight](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Meshlight)">Meshlight.</a></li>
</ul>
</p></td>
</tr>
</tbody>
</table>
<h4><a name="Directional and Sun"></a>Directional and Sun.</h4>
<p>In YafaRay there are two options to reproduce sun lighting which are Directional and Sun. Directional light is a traditional sun light model which produces parallel rays and hard-edged shadows.</p>
<p>
<img width="338" height="156" alt="imagen" src="https://github.com/user-attachments/assets/be443cd3-4589-4b76-8493-dca754cb5d1a" />

</p>
<ul>
<li><var>Light color</var> rectangle: opens a Color Picker.</li>
<li><var>Power</var>: intensity multiplier for light color.</li>
<li><var>Infinite</var>: if enabled, area covered by the directional light is infinite. If disabled, light fills a semi-infinite cylinder.</li>
<li><var>Radius</var>: if infinite is disabled, radius of the semi-infinite cylinder for directional light.</li>
</ul>

<p><var>Sun</var> light is a more advanced concept and will help us to get blurred-edged shadows when the shadow itself gets away from the casting object, as in real life. The <strong>Angle</strong> button sets the visible area of the sun. Real sun is visible in a cone angle of about 0,5º. A bigger angle mean a bigger sun, as well as softer shadows, which could be interesting for dawn or sunset scenes. A very big angle can be used to simulate sun light filtered by an overcast sky.</p>

<p>
<img width="353" height="155" alt="imagen" src="https://github.com/user-attachments/assets/aee34763-b283-4457-8adb-f13c915546b9" />

</p>
<ul>
<li><var>Light color</var> rectangle: opens a Color Picker.</li>
<li><var>Power</var>: intensity multiplier for light color.</li>
<li><var>Angle</var>: visible size of the sun light. Affects shadows.</li>
<li><var>Samples</var>: it defines the amount of samples taken to calculate the soft shadows. The more samples, the less noisy the shadows but the longer it will take to render. The total amount of light sampling depends as well on the anti-aliasing settings, as explained in <a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass)">this section</a>.</li>
</ul>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td>
<img width="300" height="400" alt="imagen" src="https://github.com/user-attachments/assets/60d95715-98a8-4aa2-8820-5145b8179619" />

</td>
<td>
<img width="300" height="400" alt="imagen" src="https://github.com/user-attachments/assets/22030ecd-e395-4886-9887-870a5d232785" />

</td>
</tr>
<tr>
<td colspan="2">Comparison between Directional (left) and Sun (right). Notice how, with a Sun light, shadows get blurred as the distance with the casting object increases.</td>
</tr>
</tbody>
</table>
<h4><a name="Area"></a>Area.</h4>
<p>Arealight is a area light type that can produce soft shadows and its shape can be seen in reflective surfaces. The arealight shadows need to be sampled several times and interpolated to reduce noise in shadows. This type of light takes more time to be computed in contrast with point light types such as spot and point.</p>
<p>
<img width="352" height="237" alt="imagen" src="https://github.com/user-attachments/assets/cdcaa516-d143-47a5-b52e-bfc43cb1ed88" />

</p>
<p>Area light size can be controlled in the <em>Area Shape</em> section although you can scale lamp size in the 3D viewport as well. When <var>Create and show geometry</var> is enabled, a rectangle in the size of the area light is generated, so that the area light gets rendered in camera and on reflective components. More lighting power is added as well to the scene. When pathtracing is used, the <var>Create and show geometry</var> option also creates caustics paths, although there exist an option to not trace caustics paths with path tracing as they tend to be extremely noisy ('none' option in Pathtracing settings, see 5.1.1).</p>
<ul>
<li><var>Light color</var> rectangle: opens a Color Picker.</li>
<li><var>Power</var>: intensity multiplier for arealight color.</li>
<li><var>Create and show geometry</var>: area light gets rendered visibly. In path tracing, it shoots caustic path rays.</li>
<li><var>Samples</var>: defines the amount of samples taken to calculate the soft shadows. The more samples, the less noisy the shadows but the longer it will take to render. The total amount of light sampling depends as well on the anti-aliasing settings, as explained in <a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass)">this section</a>.</li>
</ul>
<p>
<img width="375" height="375" alt="imagen" src="https://github.com/user-attachments/assets/034fa374-81b8-4582-893e-a8c99f825080" />

</p>
<p>Example of a rectangular visible arealight.</p>
<table border="0">
<tbody>
<tr>
<td style="background-color: #dcdcdc;" colspan="2">
<p>Related articles:</p>
<ul>
<li><a href="[/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/rendersettings#firstpass)">First anti-aliasing pass.</a></li>
<li><a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/material#glossysampling](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/material#glossysampling)">Glossy reflection sampling.</a></li>
</ul>
<p>Other area light types:<br/>
<ul>
<li><a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Point%20and%20Sphere](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Point%20and%20Sphere)">Spherelight.</a></li>
<li><a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Meshlight](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Meshlight)">Meshlight.</a></li>
</ul>
</p></td>
</tr>
</tbody>
</table>
<h4><a name="Spot"></a>Spot.</h4>
<p>Spot is a common omnilight within a directional light beam. It has got a feature to blur shadows which could be useful when this light type is used as a sun light substitute in some photonmapping scenes.</p>
<p>
<img width="259" height="350" alt="imagen" src="https://github.com/user-attachments/assets/e9cf617b-99fe-467e-8f7e-91d0ae603eb3" />
</p>
<ul>
<li><var>Light color</var> rectangle: opens a Color Picker.</li>
<li><var>Power</var>: intensity multiplier for spotlight color.</li>
<li><var>Soft shadows</var>: enables soft-edged shadows.</li>
<li><var>Samples</var>:  defines the amount of samples taken to calculate the soft shadows. The  more samples, the less noisy the shadows but the longer it will take to  render.</li>
<li><var>Shadow fuzzyness</var>: fuzzyness of the soft shadows (0 - hard shadows, 1 - fuzzy shadows)</li>
<li><var>Photon only</var>: it shots photons for indirect lighting and caustics in photon mapping methods but it is not sampled for shadows calculations.</li>
<li><var>Size</var>: angle of the spotlight beam.</li>
<li><var>Blend</var>: beam edge gradient.</li>
<li><var>Show distance and clipping</var>: draws in the 3D viewport spot distance and clipping (Blender Internal features).</li>
<li><var>Distance</var>: controls fall-off distance (Blender Internal feature).</li>
<li><var>Clip Start</var>: controls shadow map starting point (Blender Internal feature).</li>
<li><var>Clip End</var>: controls shadow map limit (Blender Internal feature).</li>
<li><var>Show cone</var>: draws spotlight cone in the 3D viewport (Blender Internal feature).</li>
</ul>
<p>In the bottom section of the spot light panel YafaRay developers have included Blender Internal spotlight geometry settings (Distance, Clip Start, Clip End, Show Cone) for more cues in beam directional control.</p>

<h3><a name="Camera settings"></a>Camera settings.</h3>

<p>The general workflow is creating or selecting an existing camera in the 3D viewport and then editing its properties using the <em>Camera</em> data section. There are four camera types in YafaRay: Architect, Angular, Orthogonal and Perspective.</p>
<p>
<img width="305" height="122" alt="imagen" src="https://github.com/user-attachments/assets/f5adaf86-bfe1-4fbc-a09e-25598681c1e1" />
</p>
<h4><a name="Architect"></a>Architect/ DOF.</h4>
<p>This camera type works like a Perspective camera type, the only difference is that the vertical component of the perspective effect is neglected, so scene vertical lines are not convergent. Depth of Field settings are available for this camera type as well. DOF settings are explained in the <a href="[https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Perspective](view-source:https://web.archive.org/web/20191114193022/http://www.yafaray.org/documentation/userguide/objects#Perspective)"><strong>Perspective/DOF</strong></a> section.</p>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td>
<img width="400" height="450" alt="imagen" src="https://github.com/user-attachments/assets/149e97ae-f048-459e-9116-85ca9e1655df" />
</td>
<td>
<img width="400" height="450" alt="imagen" src="https://github.com/user-attachments/assets/f21e28e8-5e99-4d1e-8a0b-15d31675eed6" />
</td>
</tr>
<tr>
<td colspan="2">Comparison between Perspective (left) and Architect camera (right). Notice the lack of vertical convergence in the Architect camera. Scene by Kronos<br/></td>
</tr>
</tbody>
</table>
<h4><a name="Angular"></a>Angular.</h4>
<p>A camera type useful to produce up to <span class="mainmenu"><span class="postbody">180 degree panoramas, like the ones produced by fish eye cameras. </span></span>Alternatively this camera type can be used to create a nice <a title="Perspective distortion (photography)" href="[http://en.wikipedia.org/wiki/Perspective_distortion_%28photography%29](view-source:http://en.wikipedia.org/wiki/Perspective_distortion_%28photography%29)">perspective distortion</a> in your renders. Results with this camera type are controlled by two factors: distance to the subject and <a href="[http://en.wikipedia.org/wiki/Angle_of_view](view-source:http://en.wikipedia.org/wiki/Angle_of_view)">angle of view</a>.</p>
<p>&nbsp;</p>
<div>
<img width="425" height="351" alt="imagen" src="https://github.com/user-attachments/assets/db2601e0-e5e5-4d73-8d7d-9394329551d7" />
<br/>
<div class="imgcaption">Angle of view of a camera</div>
</div>
<p><img width="301" height="166" alt="imagen" src="https://github.com/user-attachments/assets/536575c2-d206-4031-a221-2d060e8781de" /></p>
<ul>
<li><var>Angle</var>: Horizontal opening angle of the camera, takes into account camera aspect ratio to calculate the vertical opening.<var></var></li>
<li><var>Max Angle</var>: Diagonal opening of the circular render.<var></var></li>
<li><var>Mirrored</var>: Mirrors the render in the x direction, as the reflections on a light probe.</li>
<li><var>Circular</var>: Creates a circular render and shades areas outside. </li>
</ul>
<p>
<img width="450" height="329" alt="imagen" src="https://github.com/user-attachments/assets/815090f4-1294-4fef-a876-2bc1c60d3cbf" />
</p>
<p>Example of an angular camera, used to create perspective distortion. Scene by <strong>Gabich</strong>.</p>
<h4><a name="Orthogonal"></a>Orthogonal.</h4>
<p>A camera type that renders an orthographic (perpendicular) projection of the scene, without perspective effects. Camera only setting is:
</p>
<p><
<img width="303" height="97" alt="imagen" src="https://github.com/user-attachments/assets/53af1fc7-1639-4df6-9f12-fd9519a0b6ba" />

</p>
<ul>
<li><strong>Scale</strong>: Specify the scale of the ortho camera, to control camera zoom.</li>
</ul>
<p>
<img width="640" height="240" alt="imagen" src="https://github.com/user-attachments/assets/403d89ef-46ae-485c-8445-a52b52860f0d" />
<br/>Comparison between perspective camera (left) and ortho camera (right).</p>
<h4><a name="Perspective"></a>Perspective / DOF.</h4>
<p>Perspective is the standard camera mode that simulates a lenses photographic camera with perspective effects. All settings available for this camera type are used to enable and configure the depth of field (DOF) effect. The depth of field is the distance that objects appear in focus. DOF settings are:</p>
<p>
<img width="303" height="333" alt="imagen" src="https://github.com/user-attachments/assets/9456b5b4-a2bf-4fc1-b218-8cb0adc6f464" />
</p>
<ul>
<li><strong>Focal Length</strong>: distance from the focal point to the image plane in milimeters, to control camera zoom and perspective.</li>
<li><strong>Aperture</strong>: The size of the aperture determines how blurred the  out-of-focus objects will be. A rule of thumb is to keep it between  0.100 and 0.500 (0 disables DOF).</li>
<li><strong>Obj</strong>: Enter the name of the Blender object where the scene will be in focus.</li>
<li><strong>Distance</strong>: set the point in which objects will be in focus.</li>
<li><strong>Bokeh type</strong>: controls the shape of out of focus points when rendering with depth of field enabled (blur disk). This is mostly visible on very out of focus highlights in the image. There are currently seven types to choose from.</li>
<li><strong>Bokeh bias</strong>: controls the accentuation of the blur disk. Three types available, uniform, center or edge, with uniform the default.</li>
<li><strong>Bokeh rotation</strong>: rotation of the blur disk.</li>
</ul>
<p>The <strong>DOF</strong> effect depends also on the render anti aliasing settings to get a nice blurred effect. First of all it is recommended to lower AA threshold a bit, but not set it to totally zero. Setting a high number of AA passes is also not really going to make all that much difference, the main smoothness factor that makes the most difference is really the amount of AA samples. A single pass with a high number of samples may be sufficient.</p>
<h4><a name="Shift"></a>Camera Shift.</h4>
<p>
<img width="153" height="67" alt="imagen" src="https://github.com/user-attachments/assets/3fea335a-b4f6-476e-94af-5690a5c3150b" />
</p>
<p>Technically speaking, this feature shifts the image plane with respect to the focal point so the former is not longer centered. Useful for <a href="[https://web.archive.org/web/20191114193022/http://vimeo.com/11336409](view-source:https://web.archive.org/web/20191114193022/http://vimeo.com/11336409)">camera matching work</a>.</p>
<h4><a name="Shift"></a>Camera Clipping.</h4>
<img width="139" height="70" alt="imagen" src="https://github.com/user-attachments/assets/9d9288ca-c93c-47cd-aae9-a7c3f5e2ea30" />
</p>
<p>Sets the camera clipping limits. Only objects within the limits are rendered. If <span class="literal">Limits</span> in the <span class="literal">Display</span> panel is enabled, the clip bounds will be visible as two yellow connected dots on the camera line of sight. Useful to make focal lengths compatible with scenes, <a href="[https://web.archive.org/web/20191114193022/http://blenderartists.org/forum/showthread.php?251947-Yafaray-tutorial-Small-interior-01](view-source:https://web.archive.org/web/20191114193022/http://blenderartists.org/forum/showthread.php?251947-Yafaray-tutorial-Small-interior-01)">as explained here</a>,</p>
  </div>