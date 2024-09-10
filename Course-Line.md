Besides Stage Objects, building the Course Line for a chart is the most tedious part of stage creation. At the moment, there is no interface for designing the Course Line. It must all be done externally.

The basic gist for this component is as follows.

Using Blender, or any other 3d modeling software that can export to a .obj file, manually build out your desired Course Line layout. For example, here is what I created for Synchronicity. Do note, Blender uses Right Handed coordinates, while Groove Coaster is Left Handed, i.e. the X axis in Blender is reversed in Groove Coaster.

![image](https://github.com/user-attachments/assets/df87c41f-e149-4d67-85c7-1b74e74dbf1a)

It is crucial that each vertex in the course line is correctly sorted, starting at 0 and incrementing by one as you add each vertex to the line.

![image](https://github.com/user-attachments/assets/07e58283-5e7e-4046-b6a9-d5a647be3401)

Blender offers a few methods for sorting vertices.

![image](https://github.com/user-attachments/assets/f94064c5-d200-4120-a12f-9f97be5cb620)

Once your Course Line model is finished, select it and export it as a .obj file by going to File > Export > Wavefront, then use these export settings.

![image](https://github.com/user-attachments/assets/5451cab3-9fb4-4cc6-9900-b642ff3658cf)

When you have your .obj file, open up GCCompanion and drag that file into the Course Line scene. It will convert it to a courseline.csv file, which can be found in your %Appdata% > Roaming > GCCompanion folder.

Open this file in Microsoft Excel, or Google Sheets, and fill out the MS column. You can refer the provided courseline.csv file that comes with the Example Stage to see what a completed file would look like.
 

