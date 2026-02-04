<tbody>
<tr>
<td>
<p><strong>Table of Contents:</strong></p>
<ul>
<li><a href="#textmapping">Texture mapping (introduction)</a></li>
<li><a href="#textchannels">Texture Channels</a></li>
<li><a href="#proceduraltype">Procedural Texture Type</a></li>
<blockquote><li><a href="#noisebasis">Noise Basis</a></li>
<li><a href="#cloud">Clouds</a> </li>
<li><a href="#marble">Marble</a></li>
<li><a href="#wood">Wood</a> </li>
<li><a href="#musgrave">Musgrave</a></li>
<li><a href="#voronoi">Voronoi</a> </li>
<li><a href="#distorted">Distorted Noise</a></li>
<li><a href="#blend">Blend</a></li>
</blockquote>
<li><a href="#imageinput">Image Texture Type</a></li>
<blockquote><li><a href="#imgsamplingmapping">Image Sampling &amp; Mapping</a></li>
</blockquote>
<li><a href="#mappingcoords">Object Mapping Coordinates</a></li>
<li><a href="#mapto">YafaRay Influence (Map To)</a></li>
<blockquote><li><a href="#stencil">Stencil</a> </li>
<li><a href="#blending">Blending modes</a></li>
</blockquote>
</ul>
</td>
</tr>
</tbody>
</table>
<h2><a name="textmapping"></a>Texture Mapping</h2>
<p>One of the main points of the old YafRay was the close support of Blender Internal texturing features, and YafaRay keeps this tradition. In general, YafaRay supports:</p>
<ul>
<li>Multiple texture channels for modulating a material component.</li>
<li>Procedural textures for color and scalar texturing.</li>
<li>Image files (even HDR input) for color and scalar texturing.</li>
<li>Several texturing coordinates models and mapping parameters.</li>
</ul>
<p>Like in any other 3D rendering package, there are two main types of texturing: color and scalar. Color texturing is used to modulate color in a material component that allows such an input: diffuse color, mirror color and glossy color. Scalar texturing is performed in material components that do not require color information but an amount of quantity: bump, mirror amount, transparency amount, translucency amount, glossy amount and blending amount. In scalar texturing RGB values are automatically transformed into scalar values (greyscale) ranging from 1 (white) to 0 (black). It is better to use textures in grayscale mode to do scalar texturing in order to make results more predictable.</p>
<h2><a name="textchannels"></a>Texture Channels</h2>
<p>

<img width="311" height="274" alt="imagen" src="https://github.com/user-attachments/assets/a17a3f9f-a9c5-456b-87bf-897009ad8429" />

</p>
<p>YafaRay supports multiple texture channels  for each material component and for relief mapping. Blender principles are observed here: each channel can  have its own individual mapping settings and the lower channel in the  stack has got priority over the upper one. For instance, a  decal should be in a lower channel than a color texture affecting the whole  mesh. Also textures blending operations work from bottom to top.</p>
<h2><a name="proceduraltype"></a>Procedural Texture Type.</h2>
<p>A <strong>procedural texture</strong> is a computer generated image produced by  an algorithm, intended to create a realistic representation of natural  elements such as wood, marble, granite, metal, stone, and others.</p>

<p>Procedurals  can be used as a color texture or as a scalar texture in any of the  mapping options available. Colors in a procedural texture are defined  by two controls: <var>Color Picker</var> in the YafaRay Influence (Map to) panel and material diffuse color in the Material section.</p>
<p>

<img width="313" height="275" alt="imagen" src="https://github.com/user-attachments/assets/4e3e1f19-2cfd-4352-bdbc-760bfe7e929b" />

</p>
<p>Procedural  textures supported are: Distorted Noise, Musgrave, Voronoi, Marbre, Wood, Clouds, and Blend. Besides, there is an additional  "RGB-cube" procedural type only available by XML output.</p>

<h3><a name="noisebasis"></a>Noise Basis</h3>

<p><strong>Noise Basis</strong>, which is a setting available for most procedural types, governs the structural appearance of the procedural texture. <var>Noise Basis</var> types available in YafaRay are:</p>

<img width="625" height="320" alt="imagen" src="https://github.com/user-attachments/assets/fdd4a46d-8160-4e2d-8d33-7ef3a5a951a1" />

</p>
<p>These are the settings supported in each procedural type:</p>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td colspan="2" valign="bottom" align="left">
<h3><a name="cloud"></a>Clouds</h3>
<p>Useful for soft bump mapping of irregular surfaces.</p></td>
</tr>
<tr>
<td style="width: 200px;" valign="top" align="left">

<img width="250" height="250" alt="imagen" src="https://github.com/user-attachments/assets/8718482b-109a-4a1a-93f3-e89762185b0f" />

</td>
<td valign="top" align="left">
<p>

<img width="237" height="158" alt="imagen" src="https://github.com/user-attachments/assets/5cdc3641-ed44-43f8-8d45-675d2571b6e7" />

</p>
<ul>
<li><var>Soft&nbsp; / Hard noise</var>: Noise strength.</li>
<li><var>Noise Size</var>: sets scaling for noise.</li>
<li><var>NoiseDepth</var>: Depth of calculation, the higher the more detail for noise.</li>
<li><var>Noise Basis</var>: basis used for turbulence.</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2" valign="bottom" align="left">
<h3><a name="marble"></a>Marble</h3>
<p>Useful for marble. ;)</p></td>
</tr>
<tr>
<td valign="top" align="left">

<img width="250" height="250" alt="imagen" src="https://github.com/user-attachments/assets/fb983b8d-2cf6-400c-9b1d-b76fb07041e9" />

</td>
<td valign="top" align="left">
<p>

<img width="276" height="204" alt="imagen" src="https://github.com/user-attachments/assets/3336423a-ff58-4d1f-ac2a-1a61a099a97e" />

</p>
<ul>
<li><var>Sharpness</var> (soft, sharp, sharper): Noise definition.</li>
<li><var>Shape</var> (sin, saw, tri): band type.</li>
<li><var>Soft&nbsp; / Hard noise</var>: Noise strength.</li>
<li><var>Basis</var>: basis used for turbulence.</li>
<li><var>Size</var>: sets scaling for noise.</li>
<li><var>Depth</var>: Depth of calculation, the higher the more detail for noise.</li>
<li><var>Turbulence</var>: amount of turbulence for bands.</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2" valign="bottom" align="left">
<h3><a name="wood"></a>Wood</h3>

<p>Useful for basic bands and noise with a structure.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">&nbsp;

<img width="250" height="250" alt="imagen" src="https://github.com/user-attachments/assets/ce3a7c5a-6c03-4502-a2d8-51f9d0f569b4" />

</td>
<td valign="top" align="left">
<p>&nbsp;

<img width="285" height="175" alt="imagen" src="https://github.com/user-attachments/assets/4b361d01-318a-457c-9b87-d32453fb263b" />

</p>
<ul>
<li>B<var>ands / BandNoise</var>: the procedural is arranged in bands.</li>
<li><var>Rings / RingNoise</var>: the procedural is arranged in rings.</li>
<li><var>Shape</var> (sin, saw, tri): band type.</li>
<li><var>Soft / Hard Noise</var>: Noise strength.</li>
<li><var>Size</var>: sets scaling for noise.</li>
<li><var>Turbulence</var>: amount of turbulence for bands or rings.</li>
<li><var>Noise Basis</var>: basis used for turbulence.</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2">
<h3><a name="musgrave"></a>Musgrave</h3>
<p>Very flexible. Useful for  terrain and rock surfaces. The <var>Intensity Scale </var>control is useful to localise the result.</p></td>
</tr>
<tr>
<td valign="top" align="left">

<img width="250" height="250" alt="imagen" src="https://github.com/user-attachments/assets/5dd2a781-c2b7-43c2-b325-5ac02106d0f4" />

</td>
<td valign="top" align="left">
<p>

<img width="266" height="203" alt="imagen" src="https://github.com/user-attachments/assets/e00ed135-468c-40cd-a0b9-91d43de33915" />

</p>
<ul>
<li><var>Musgrave type</var>: fractal noise algorithm (<var>Hetero Terrain not supported)</var>.</li>
<li><var>Dimension</var>: contrast between consecutive layers, for detail.</li>
<li><var>Lacunarity</var>: gap between layers.</li>
<li><var>Octaves</var>: layers of noise used.</li>
<li><var>Intensity</var>: overall intensity of texture.</li>
<li><var>Noise Basis</var>: basis used for turbulence.</li>
<li><var>Size</var>: sets scaling for noise.</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2" valign="bottom" align="left">
<h3><a name="voronoi"></a>Voronoi</h3>
<p>Voronoi is a procedural type with a cellular look. Very flexible. Useful for organic surfaces.<br/></p></td>
</tr>
<tr>
<td valign="top" align="left">

<img width="250" height="250" alt="imagen" src="https://github.com/user-attachments/assets/3f220305-9f30-4c3e-8372-21896d7fc2f9" />

</td>
<td valign="top" align="left">
<p>

<img width="264" height="217" alt="imagen" src="https://github.com/user-attachments/assets/b94e56b0-c57e-498e-b167-0811ec9500b0" />

</p>
<ul>
<li><var>Distance Metric</var>: shape of the cells.</li>
<li><var>Coloring</var>: color of the cells.</li>
<li><var>Intensity</var>: overall intensity of texture.</li>
<li><var>Size</var>: cell size.</li>
<li><var>Feature Weights</var> (1, 2, 3, 4): defines distances between each cell.</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2" valign="bottom" align="left">
<h3><a name="distorted"></a>Distorted Noise</h3>
<p>Complex and versatile.<br/></p></td>
</tr>
<tr>
<td valign="top" align="left">

<img width="250" height="250" alt="imagen" src="https://github.com/user-attachments/assets/001bfb77-a686-47c3-aaa0-a283bafd1a15" />

</td>
<td valign="top" align="left">
<p>

<img width="265" height="108" alt="imagen" src="https://github.com/user-attachments/assets/b45caed7-c8ae-47e8-b22e-9601d2498db1" />

</p>
<ul>
<li><var>Distortion</var>: amount of distortion.</li>
<li><var>Size</var>: sets scaling for noise.</li>
<li><var>Noise Distortion</var>: basis used for distortion.</li>
<li><var>Noise Basis</var>: noise to distort.</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2">
<h3><a name="blend"></a>Blend</h3>
<p>Gradient effects and for stencil.</p></td>
</tr>
<tr>
<td>

<img width="250" height="250" alt="imagen" src="https://github.com/user-attachments/assets/d88e58ce-950e-4113-adb5-5168c1943616" />

</td>
<td valign="top" align="left">&nbsp;</td>
</tr>
<tr>
<td style="background-color: #dcdcdc;" colspan="2">
<p>Related articles:</p>
<ul>
<li><strong><a href="[/web/20191117072330/http://www.yafaray.org/documentation/userguide/matmodulation](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/matmodulation)">Material Modulation.</a></strong></li>
<li><a href="[/web/20191117072330/http://www.yafaray.org/documentation/userguide/volumetrics#types](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/volumetrics#types)">Volume types.</a></li>
<li><a href="[/web/20191117072330/http://www.yafaray.org/documentation/userguide/volumetrics#noisevolumetext](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/volumetrics#noisevolumetext)">The NoiseVolume Texture</a></li>
</ul>
</td>
</tr>
</tbody>
</table>
<h2><a name="imageinput"></a>Image Texture Type</h2>
<p>Texture input is done by selecting <var>Image</var> as a Texture Type  and loading the image in the 'Map Image' panel. You can  use several  texture channels for modulating just one component or several ones.  YafaRay 8-bits supported formats are tga, jpeg and png. YafaRay also  supports 16-bits tiff, exr  and hdr.</p>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td style="width: 250px;" valign="top" align="left">

<img width="267" height="583" alt="imagen" src="https://github.com/user-attachments/assets/ee0e4bf6-8624-49e9-88f4-bfbcc89893f6" />

</td>
<td valign="top" align="left">
<p><em><strong>Source:</strong></em> <strong>Single image</strong> and <strong>Image Sequence</strong> are supported.</p>
<p><em><strong>Input Color Space</strong></em>: Use <strong>sRBG</strong> for 8-bits formats and <strong>Raw</strong> for high dynamic range formats.</p>
<p><strong><var>UseAlpha</var></strong>: Renders the texture alpha channel as transparent (if it exists), white otherwise. Enabled by default.</p>
</td>
</tr>
</tbody>
</table>
<table style="background-color: #faebd7;" border="0">
<tbody>
<tr>
<td>
<p><strong>Note:</strong> YafaRay can not load Blender encapsulated textures. If your Blender file has got encapsulated data, you must unpack first (File&gt;External Data&gt;Unpack). YafaRay will load textures from the created 'textures' folder.</p>
<p>During the rendering process, the Blender back console shows up messages when a texture image can't be loaded by YafaRay. Pay attention to them!</p>
<p>If your file is unpacked but YafaRay can't load textures, be sure that the path selected in the 'Image' panel points to the actual location of the file in your HD.</p>
</td>
</tr>
</tbody>
</table>
<h3><a name="imgsamplingmapping"></a>Image Sampling &amp; Mapping</h3>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td style="width: 250px;" valign="top" align="left">

<img width="244" height="267" alt="imagen" src="https://github.com/user-attachments/assets/9b8aafd3-7767-43db-a3c6-8d46b4e34c7e" />

</td>
<td valign="top" align="left">
<ul>
<li><var>Flip X/Y Axis</var>: flips the texture's X and Y axis.</li>
<li><var>UseAlpha</var>: Renders the texture alpha channel as transparent (if it exists), white otherwise.</li>
<li><var>CalcAlpha</var>: transform RGB values into amount of transparency, for mapping transparency or translucency in the shinydiffuse material.</li>
</ul>
<p>Texture extension:</p>
<ul>
<li><var>Extend</var>: the colour of the edge is extended outside the image.</li>
<li><var>Clip</var>: an alpha value of 0.0 is returned outside the image. This allows you to 'paste' a small logo on a large object.</li>
<li><var>Clipcube</var>: outside a cube-shaped area around the image, an alpha value of 0.0 is returned.</li>
<li><var>Repeat</var>: The image is repeated horizontally and vertically as often as set in <span class="literal">Xrepeat</span> and <span class="literal">Yrepeat</span></li>
<li><var>Checker</var>: a checkerboard is made. <span class="literal">Mortar</span> governs the distance between the checkers.</li>
</ul>
<p>&nbsp;</p>
<ul>
<li><var>Xrepeat, Yrepeat</var>: sets a repetition multiplier in the corresponding direction.</li>
<li><var>Crop Mix X, Y - Crop </var><var>Max X, Y</var>: Use these to crop, or choose a portion of the texture.</li>
</ul>
</td>
</tr>
</tbody>
</table>
<h2><a name="mappingcoords"></a>Object Mapping Coordinates</h2>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td style="width: 250px;" valign="top" align="left">

<img width="245" height="187" alt="imagen" src="https://github.com/user-attachments/assets/cffd9ac5-d09d-4ac1-a74e-77c1279426eb" />

</td>
<td valign="top" align="left">
<p>Coordinates supported:</p>
<ul>
<li><var>Global</var>: the texture uses the scene's Global 3D coordinates for mapping.</li>
<li><var>Object</var>:  Uses a child Object's texture space as source of coordinates. The  Object name must be specified in the text button on the right. Often  used with Empty objects.</li>
<li><var>UV</var>: UV coordinates are used for texturing. </li>
<li><var>Generated</var>: the texture uses the object's local space.</li>
<li><var>Win</var>: the texture uses the screen coordinates.</li>
</ul>
<p>Projection modes:</p>
<ul>
<li><var>Flat, Cube, Tube, Sphere</var>: use them depending on the overall shape of the object. Use <var>Flat</var> for UV mapping.</li>
</ul>
<p>Other settings:</p>
<ul>
<li><var>Offset X, Y, Z</var>: moves the texture.</li>
<li><var>Size X, Y, Z</var>: scales the texture.</li>
<li><var>X, Y, Z</var> axis: Re-orders the X, Y and Z coordinates.</li>
</ul>
</td>
</tr>
</tbody>
</table>
<table style="border: 1px solid #778899; width: 550px;" border="1">
<tbody>
<tr>
<td>
<p>

<img width="250" height="250" alt="imagen" src="https://github.com/user-attachments/assets/98b386b6-3431-4513-92f6-682c165320f8" />

</p>
<p>The image above is an example of <strong>Generated</strong> coordinates mapping and object projection. Notice how the texture adapts to the objects position and size. Besides, each object is using a suitable projection mode, so each surface is perpendicularly mapped.</p>
</td>
</tr>
</tbody>
</table>
<h2><a name="mapto"></a>YafaRay Influence (Map To)</h2>
<table style="width: 800px;" border="0">
<tbody>
<tr>
<td style="width: 250px;" valign="top" align="left">
<img width="750" height="267" alt="imagen" src="https://github.com/user-attachments/assets/185c7d63-6b08-41ee-b82c-e47defb5abb8" />

</td>
<td valign="top" align="left">
<ul>
<li><var>Modulation modes (Diffuse color, Mirror amount, Mirror color, etc.)</var>: the texture modulates the material property selected. Modes supported depend on the YafaRay material used (see it in the <a href="[https://web.archive.org/web/20191117072330/http://www.yafaray.org/node/219/documentation/userguide/matmodulation](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/node/219/documentation/userguide/matmodulation)">materials modulation section</a>).  Negative mode is supported. More than one modulation mode can be  selected; in this case different material properties will be modulated  with the same texture channel. Displacement mapping is only supported  through a mesh modifier (more info <a href="[https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/matmodulation#displacementmap](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/matmodulation#displacementmap)">here</a>).</li>
<li><var>Blending modes</var>: How this channel interacts with other  channels above it. Supported modes are mix, add, multiply, substract,  screen, difference, darken, lighten. More info <a href="[https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/textureinput#blending](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/textureinput#blending)">here</a>.</li>
<li><var>Stencil</var>: the texture is used as a mask for all following textures. More info <a href="[https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/textureinput#stencil](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/textureinput#stencil)">here</a>.</li>
<li><var>Negative</var>: produces a negative of the texture. </li>
<li><var>No RBG</var>: Converts a texture into a gradient, the two extremes of the gradient scale being Material main color and color set in <var>Color Swatch</var>.</li>
<li><var>Color Swatch</var>: A sort of a secondary color, to be mixed with Material diffuse color in procedural textures and in the <var>No RBG</var> feature.</li>
<li><var>Dvar</var>: default value for scalar type textures (Mirror Amount, Transparency, etc..)</li>
</ul>
</td>
</tr>
</tbody>
</table>
<h3><a name="stencil"></a>Stencil</h3>
<p>Stencil is a texturing feature that allows for mixing two texture channels in a controlled way, by using an intermediate mask texture. This feature can be used as well to set invisible parts of a texture, by using a stencil channel below. White value in the mask texture renders the above texture channel invisible.</p>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td style="width: 285px;" valign="top" align="left">

<img width="285" height="251" alt="imagen" src="https://github.com/user-attachments/assets/f9b7bac2-1214-47ba-8992-a3931ab53b72" />

</td>
<td valign="top" align="left">

<img width="237" height="126" alt="imagen" src="https://github.com/user-attachments/assets/ab4bd49a-77cc-4dd2-8824-4db1e09bcac8" />

</td>
</tr>
<tr>
<td colspan="2" valign="top" align="left">The images above show an example of a stencil setup. On the left there are the textures used and on the right the texture channels arrangement.</td>
</tr>
</tbody>
</table>
<p>

<img width="266" height="264" alt="imagen" src="https://github.com/user-attachments/assets/c559a861-6ee1-4bbd-ac45-add924f9ddb7" />

</p>
<p>The image above shows the 'Map to' panel of the <strong>stencil</strong> texture channel. Notice that the <var>Diffuse Color</var>, <var>Stencil</var> and <var>No RGB</var> buttons are enabled.</p>
<p>

<img width="256" height="204" alt="imagen" src="https://github.com/user-attachments/assets/1abf6aae-90fe-4a69-b280-cc841ae4d4d9" />

</p>
<p>The final result.</p>
<table style="background-color: #dcdcdc;" border="0">
<tbody>
<tr>
<td>Related articles: <strong><a href="[/web/20191117072330/http://www.yafaray.org/documentation/userguide/matmodulation](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/matmodulation)">Material Modulation.</a></strong></td>
</tr>
</tbody>
</table>
<h3><a name="blending"></a>Blending modes</h3>
<table style="width: 650px;" border="0">
<tbody>
<tr>
<td valign="top" align="left">
<p><strong>Blending modes</strong> are used to determine how two texture channels are blended into each other. The default blend mode is Mix, which is used to hide the upper channel with whatever is present in the lower channel (remember that in Blender, textures have a higher visibility priority the lower they are in the channels stack). However, as each pixel in a texture has a numerical representation, a large number of mathematical ways to blend two channels is possible.</p>
<p>This feature can be used to add complexity and richness to your texturing works. Supported modes are mix, add, multiply, substract, screen, difference, divide, darken and lighten.</p>
</td>
<td>

<img width="560" height="387" alt="imagen" src="https://github.com/user-attachments/assets/0e85f012-9f3a-4506-890c-9d9cf07617b3" />

</td>
</tr>
</tbody>
</table>
<table style="width: 550px;" border="0">
<tbody>
<tr>
<td colspan="2" valign="top" align="left">
<p>We are going to blend two textures: on the left is the <strong>base</strong> texture, on the right the <strong>blend</strong> texture. Please look at them carefully.</p>
<p>

<img width="214" height="128" alt="imagen" src="https://github.com/user-attachments/assets/2e1e8207-beee-41dd-8e60-5c23ba69e5bd" />

</p>
</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="281" alt="imagen" src="https://github.com/user-attachments/assets/a7568b76-ada2-4a81-a8d2-38753224e185" />

</td>
<td valign="top" align="left">

<img width="275" height="281" alt="imagen" src="https://github.com/user-attachments/assets/ddf8a6f9-49e0-4b31-8d83-911186168357" />
</td>
</tr>
<tr>
<td>Base texture.</td>
<td>Blend texture.</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="262" alt="imagen" src="https://github.com/user-attachments/assets/b79e92d9-8788-4a3d-954e-98fbe423ce07" />

</td>
<td valign="top" align="left">
<h3>Add</h3>
<p>A very basic blending mode. It simply adds pixel values of one channel with the other (a+b). In case of values above 1, white is displayed. This mode is commutative (base and blend channels can be swapped)</p>
<p>Notice how the black values in the blend texture don't affect the base texture, since a+0=a</p>
</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="262" alt="imagen" src="https://github.com/user-attachments/assets/0b32299b-b3d6-4996-bd4f-f3d2b72b190f" />

</td>
<td valign="top" align="left">
<h3>Subtract</h3>
<p>This blend mode simply subtracts pixel values of the base channel with the blend channel (a-b). In case of negative values, black is displayed.</p>
<p>Notice how black values in the blend texture don't affect the base texture since a-0=a, while white values produce a black result.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="262" alt="imagen" src="https://github.com/user-attachments/assets/ddf95865-4258-48a3-9bab-f5375cfb07d1" />

</td>
<td valign="top" align="left">
<h3>Multiply</h3>
<p>Multiply is a basic blending mode for darkening areas of a texture.<br/>Pixels from both channels are simply multiplied by each other. This returns a darker result than both input parameters, except if one of them equals to 1 (white). Completely white values do not change the base texture at all (and vice versa) - completely black values give a black result.</p>
<p>This mode is commutative (base and blend channels can be swapped)</p>
</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="262" alt="imagen" src="https://github.com/user-attachments/assets/b12d7e01-3e2c-48ee-9c5e-8a7b37e728cc" />

</td>
<td valign="top" align="left">
<h3>Screen</h3>
<p>Screen is a basic blend mode for lightening areas of a texture.</p>
<p>It is the opposite of 'multiply' mode. It returns a brighter result than both input parameters in most cases, except if one of them equals 0 (black). Completely black values in the blend channel do not change the base at all (and vice versa) - completely white gives a white result.</p>
<p>This mode is commutative, channels can be swapped.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="262" alt="imagen" src="https://github.com/user-attachments/assets/71305535-1249-46b0-b5a3-10c166146bbf" />

</td>
<td valign="top" align="left">
<h3>Difference</h3>
<p>Subtracts either the blend texture from the base texture or the base texture from the blend texture, depending on which is brighter, to get always a positive result. Blending with black produces no change as a-0=a. Blending with white inverts the picture (1-a).</p>
<p>This kind of blending produces a lot of variation. This mode is commutative as well.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="262" alt="imagen" src="https://github.com/user-attachments/assets/67c78142-10b5-4652-85dc-71ee32603a85" />

</td>
<td valign="top" align="left">
<h3>Divide</h3>
<p>This mode simply divides pixel values of the base texture with the blend texture (a/b). The darker the blend texture is, the lighter the result. However, remember that it is not a linear function, so the result easily reaches the upper limit with regular factors, since a/0=∞.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="262" alt="imagen" src="https://github.com/user-attachments/assets/831155b6-6c4b-4815-bc4b-e4906f89feb6" />

</td>
<td valign="top" align="left">
<h3>Darken</h3>
<p>Pixels from both channels are compared to each other, the darkest one is taken.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">

<img width="550" height="262" alt="imagen" src="https://github.com/user-attachments/assets/1180ade5-d719-4709-a7ec-5cbabbcb6422" />

</td>
<td valign="top" align="left">
<h3>Lighten</h3>
<p>Pixels from both channels are compared to each other, the lightest one is taken.</p>
</td>
</tr>
<tr>
<td style="background-color: #d3d3d3;" colspan="2" valign="top" align="left">Related articles: <strong><a href="[/web/20191117072330/http://www.yafaray.org/documentation/userguide/matmodulation](view-source:https://web.archive.org/web/20191117072330/http://www.yafaray.org/documentation/userguide/matmodulation)">Material Modulation.</a></strong></td>
</tr>
</tbody>
</table>
  </div>