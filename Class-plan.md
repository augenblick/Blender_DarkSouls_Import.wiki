```
in FLVER file
    Model
        Mesh
            Vertex
                Position
                UV data
                LightMap UV data
                Normals
                Bone weights
    
            Faces
                figure out face ordering
                figure out normals (right-hand rule?)
                
            material reference(?)
            textures references(?)

havok data (.hkx)

Material (.mtd)
    Texture

Bones



class FLVER_parser --------------
    public model obtainModel
    private mesh obtainMesh
    
class Model -------------
    List MeshList
    
class Mesh ----------
    List VertexList
    List FaceList

class Vertex ----------
    vec3 Position
    vec2 Diffuse UVs
    vec2 Lightmap UVs
    vec3 Normals
    Scalar Bone weights
    
class Face ----------
    Vertex3 vertices
```