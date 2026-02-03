<p>Table of content:</p>
<ul>
<li><a href="[#outputworkflow](view-source:https://web.archive.org/web/20191125150504/http://www.yafaray.org/documentation/userguide/renderoutput260#outputworkflow)">General Workflow</a></li>
<li><a href="[#linearworkflow](view-source:https://web.archive.org/web/20191125150504/http://www.yafaray.org/documentation/userguide/renderoutput260#linearworkflow)">Linear Workflow in YafaRay</a></li>
<li><a href="[#optimallayout](view-source:https://web.archive.org/web/20191125150504/http://www.yafaray.org/documentation/userguide/renderoutput260#optimallayout)">Blender windows layout for optimal work</a></li>
<li><a href="[#blendernodes](view-source:https://web.archive.org/web/20191125150504/http://www.yafaray.org/documentation/userguide/renderoutput260#blendernodes)">Working with Blender Compositing Nodes Editor</a></li>
</ul>
</td>
</tr>
</tbody>
</table>
<h3><a name="outputworkflow"></a>General Workflow</h3>
<p>The YafaRay addon in Blender basically pass renders into Blender Compositor in linear high dynamic range, the same way Blender Internal or Cycles do.<br/>
<img width="800" height="477" alt="imagen" src="https://github.com/user-attachments/assets/31c65027-4936-4897-87ca-f2501e3a4d70" />

Blender render pipeline.</p>
<p>Users can as well save YafaRay renders automatically into the hard disk every time a YafaRay render is finished. Basically there are 3 ways to output YafaRay renders in Blender when a job is finished:</p>
<ol>
<li>From Blender <strong>UV/Image editor</strong> with <strong>F3</strong>, which saves YafaRay renders into disk. Several image formats are available, including HDR formats.<br/>
<img width="429" height="309" alt="imagen" src="https://github.com/user-attachments/assets/2094cf6e-7402-4a8b-a4c9-3082349e3605" />
</li>
<li>The <strong>Render Layers</strong> node will load last render produced with the YafaRay engine into Blender <strong>Compositing Nodes Editor</strong> as well.<br/>

<img width="353" height="322" alt="imagen" src="https://github.com/user-attachments/assets/f648d485-10f5-4497-b0aa-2fc9935cb031" />

</li>
<li>You can save automatically into the hard disk every time YafaRay finishes rendering, by enabling the YafaRay option <strong>Render: Image File</strong>. Renders will be saved into the location and using the format specified in the section <strong>Output</strong>. With this workflow you can save a multilayer OpenEXR file with main render pass, alpha pass and z-depth pass.<br/>

<img width="392" height="443" alt="imagen" src="https://github.com/user-attachments/assets/320aafc1-f5ae-40ab-be84-9c410bdab386" />

<p>When render is set to <strong>Image file</strong>, YafaRay automatically saves into the hard disk when rendering is finished, as set in the <strong>Output</strong> section. If <strong>EXR</strong> output, <strong>Render depth map</strong> and <strong>RGBA</strong> are enabled, a multilayer EXR will be produced with such render passes. This is a good option for animation frames output.</p>
</li>
</ol>
<p>Remember that you can load YafaRay renders from the hard disk into the Blender <strong>Compositing Nodes Editor</strong> using the node <strong>Add &gt;Input &gt;Image</strong>.</p>
<h3><a name="linearworkflow"></a>Linear Workflow in YafaRay</h3>
<p>In order to work using a linear workflow and to take advantage of Blender Color Management and compositing tools, YafaRay needs to have input images and colors changed into linear space before processing them and then passing the final render data to Blender Compositor using a linear space as well. For this flow to work automatically, users need to set just two controls in YafaRay general settings panel:</p>
<ul>
<li>Gamma input: 2.20 for texture and color inputs using sRGB color space.</li>
<li>Gamma: 1.00 for linear render output.</li>
</ul>
<p>This workflow is compatible with <strong>Blender Color Management</strong> enabled using <strong>sRGB color space</strong>. It will produce correct linear HDR data for editing work in the Blender Compositor and for EXR Image file output.</p>
<p>

<img width="364" height="308" alt="imagen" src="https://github.com/user-attachments/assets/3e2e5fa0-5ca7-47ad-94e3-c3ddb871a32f" />

<br/>Users will need to use <strong>Gamma output = 2.2</strong> only when Render is set to <strong>Image file</strong> using an image file format using the sRGB color space (TIFF, TGA, JPG, PNG). Anyway, it is recommended to save always a EXR version of your work (even animations) and to use lossless graphic format for 8-bits color, such as PNG.</p>
<h3><a name="optimallayout"></a>Blender windows layout for optimal work</h3>
<p>Users will need to render into an active Blender <strong>UV/Image editor</strong> window in order to take advantage of the non-blocking nature of the YafaRay rendering event, so they can keep on working on the scene while the rendering process is running. To make this possible, render Display should be dumped into an available <strong>UV/Image editor</strong> window, as shown in the image below.</p>
<p>

<img width="1044" height="483" alt="imagen" src="https://github.com/user-attachments/assets/7e86dbe8-9531-42cd-ae4b-ed82c80ba101" />

</p>
<h2><a name="blendernodes"></a>Working with Blender Compositing Nodes Editor</h2>
<p><strong>Blender compositing nodes</strong> editor is a neutral tool that is intended to work with any kind of input, either from the render pipeline or image data sourced from the hard disk. The compositing nodes editor works always in linear high dynamic range mode, and it is a great open source tool for compositing and tonemapping work.<br/><br/>Users can load YafRay renders in the nodes compositor through the default <strong>Render Layers</strong> node. If you want to update automatically the nodes tree every time rendering is finished, <strong>Compositing</strong> option should be enabled in the Post Processing panel. You can load into the composition YafaRay renders from other scenes within the blend file as well as from the hard disk with the the node <strong>Add &gt;Input &gt;Image</strong>.</p>
<p>
<img width="992" height="786" alt="imagen" src="https://github.com/user-attachments/assets/56c8671c-65f4-40df-b710-772b3b3f1eb8" />
<br/><br/>In the example above, two EXR yafaray renders from the hard disk and the YafaRay render output from the Blender pipeline are mixed in the nodes compositor. <strong>Compositing</strong> is enabled for automatic update of the nodes tree each time rendering is finished.</p>
  </div>