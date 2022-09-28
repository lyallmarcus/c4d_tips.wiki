# Tips on how to do things I forget how to do.

**Texturing Multiple Redshift Mesh Lights:**

1) Load the image that you want to use into a mesh light before you make multiples. It goes in the color channel.

2) The mapping of the texture is dependent on the UVW tag of the mesh you are using. It doesn't work with flat mapping.

3) If you want to arrange your exploded screen by putting the meshes in a cloner, you need to position the meshes first and then link them to the mesh lights.







**Getting a texture to stick to multiple objects, to generate UVW tags for Unreal and Redshift Mesh Lights.**

1) Group your objects.

2) Put a material onto the group null and map it how you want. Use the 'fit to object'. (Use include all sub-objects)

3) Right click on Group material tag and hit 'Copy tag to children'

4) Select all texture tags of children. Right click and hit 'Generate UVW Co-ordinates'

5) Delete the material tags from all the children. You're left with the Phong tags and your new UVW tags.

6) Re-apply the material to your children objects. Now all of them are mapped with UVW tags.



