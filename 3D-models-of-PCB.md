Having 3D model is crucial for checking before production.

Best way to do it is to convert PCB to KiCad, add missing 3D parts and export to STEP.

If needed models can be exported to format known to blender (VRML).

Blender would be better for some rendering/animation purpose, but for checking dimensions we can use freecad.

Always export 3D model in default directory it will use parts from same directory so if you export to some other directory parts will not show up on your board.

First we need to convert board to KiCad.

That is done by opening KiCad and select Import -> EAGLE CAD

![Import](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/1_import.png)

After conversion we just need to open PCB file

![PCB](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/2_open_PCB.png)

PCB will show, but without 

![PCB](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/3_kicad_pcb.png)

We need to start DRC

![DRC](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/4_start_DRC_Control.png)

And select yes for refill polygons

![Refill](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/5_zoneRefill.png)

Next double click on each part that is missing 3D model and select appropriate model, you can find models installed by KiCad or on manufacturer webpage. You can also check snapeda.

![AddModel](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/6_doubleClick_selectModel.png)

Test on KiCad Render by selecting 3D view

![3DView](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/7_KicadRender.png)

When all is done you can export STEP file

![Export](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/8-export_Step.png)

And import into freecad

![Import](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/7_kicad_Render_Import_freeCad.png)

Do same for each module and import them all in freecad

![Import](https://github.com/prasimix/DIB-v2/blob/master/pics/tutorial/3D_models/10_adding_modules.png)
