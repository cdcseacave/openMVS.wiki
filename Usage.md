Next an usage example of the available modules is presented. For this we used the [Sceaux Castle](https://github.com/openMVG/ImageDataset_SceauxCastle) images and [OpenMVG](https://github.com/openMVG/openMVG) pipeline to recover camera positions and the sparse point-cloud. Please note that all output presented here is the original output obtained automatically by the OpenMVS pipeline, with no manual manipulation of the results. The complete example (including Windows x64 binary for the modules) can be found at [OpenMVS_sample](https://github.com/cdcseacave/openMVS_sample).

## Import Scene from OpenMVG

After reconstructing the scene, OpenMVG will generate by default the `sfm_data.json` file containing camera poses and the sparse point-cloud. Using the importer tool, we convert it to the OpenMVS project `scene.mvs`:

```
InterfaceOpenMVG2 -i sfm_data.json -o scene.mvs
```

To import a scene reconstructed by OpenMVG using the old BAF ASCII interface, composed by an image list `images.txt` and the reconstructed scene `scene.baf`, run the following:

```
InterfaceOpenMVG -i scene.baf -l images.txt -o scene.mvs
```

A typical sparse point-cloud obtained by the previous steps will look like this:

![sparse point-cloud](https://github.com/cdcseacave/openMVS_sample/blob/master/Sparse.jpg)

## Dense Point-Cloud Reconstruction (optional)

If there are missing scene parts, the dense reconstruction module can recover them by estimating a dense point-cloud:

```
DensifyPointCloud scene.mvs
```

The obtained dense point-cloud (please note the vertex colors are roughly estimated only for visualization, they do not contribute farther down the pipeline):

![dense point-cloud](https://github.com/cdcseacave/openMVS_sample/blob/master/scene_dense.jpg)

## Rough Mesh Reconstruction

The sparse or dense point-cloud obtained in the previous steps is used as the input of the mesh reconstruction module:

```
ReconstructMesh scene_dense.mvs
```

The obtained mesh:

![rough mesh](https://github.com/cdcseacave/openMVS_sample/blob/master/scene_dense_mesh.jpg)

## Mesh Refinement (optional)

The mesh obtained either from the sparse or dense point-cloud can be further refined to recover all fine details or even bigger missing parts. Next the rough mesh obtained only from the sparse point-cloud is refined:

```
RefineMesh scene_mesh.mvs
```

The mesh before and after refinement:

![rough mesh](https://github.com/cdcseacave/openMVS_sample/blob/master/scene_mesh.jpg)
![refined mesh](https://github.com/cdcseacave/openMVS_sample/blob/master/scene_mesh_refine.jpg)

## Mesh Texturing

The mesh obtained in the previous steps is used as the input of the mesh texturing module:

```
TextureMesh scene_dense_mesh.mvs
```

The obtained mesh plus texture:

![textured mesh](https://github.com/cdcseacave/openMVS_sample/blob/master/scene_dense_mesh_texture.jpg)
