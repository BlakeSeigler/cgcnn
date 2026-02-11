- How do we deal with the variable inputs?
- How do we deal with the variable outputs?
- How do I make the new head layer, like what structure?
- How does the structure batching work?
- What features for each node do we need to include
    > atom number
    > ...
- If I remove pooling, does this removce my unit cell invariance and if so then how do i fix it?



Data Structure
- Dataset (contains structures)
    input, target, cif_id

        > input
            atom_fea (matrix corresponding to the atomic number in the atom_init)
            nbr_fea (list containing lists of atomic feature vectors from atom_init of a given atoms neighbors)
            nbr_fea_idx (list containing lists of atomic numbers of the neighbors of a given atom)

        > target
            torch.tensor -- this is the value you're trying to predict per input tensor
        > cif_id
            # just a string cif id for the structure


*the paper mentions both endge feature vecotrs and node feature vectors? i'm guessing the atom_fea is the node but are the nbr_fea going to be the edge feature vectors?



#TODO
- check the pooling layer and how to maintain spatial invariance for the unit cells
- read how certain people make these models local
- understand the neighbor feature vectors and why?