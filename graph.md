* we can contruct an empty graph.
* every graph has dict represent its nodes (key is id and value is the node object), integer mc to count changes to the graph and integer to count anount of edges.
* v_size function return the size of the graph nodes dict.
* e_size funcyion return the graph edges counter.
* get_all_v function return the graph nodes dict.
* all_in_edges_of_node function return the specific node dict represent the nodes who can reach the current node with 1 edge.
* all_out_edges_of_node function return the specific node dict represent the nodes we can reach from the current node with 1 edge.
* get_mc function return the graph changes counter.
* add_edge function will insert the new edge data to the 2 nodes dicts and update the graph counters.
* add_node function will insert new key and value (which we will create) to the graph nodes dict. then update its changes counter (mc).
* remove_node function will remove the node data from all required nodes dicts and then remove the node from the graph nodes dict (and update all the counters in the procces).
* remove_edge function will update the 2 nodes dicts and uodate the graph counters.