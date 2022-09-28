Tips on how to do things I forget how to do.

Getting a texture to stick to multiple objects, to generate UVW tags for Unreal and Redshift Mesh Lights.

1) Group your objects.

2) Put a material onto the group null and map it how you want. Use the 'fit to object'. (Use include all sub-objects)

3) Right click on Group material tag and hit 'Copy tag to children'

4) Select all texture tags of children. Right click and hit 'Generate UVW Co-ordinates'

5) Delete the material tags from all the children. You're left with the Phong tags and your new UVW tags.

6) Re-apply the material to your children objects. Now all of them are mapped with UVW tags.



