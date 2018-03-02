JavaScript Object Notation as a form for a TG is exemplified below.
JSON is convenient for storage and transmission of individual
documents and tiers, such as between server and client.  A client may
request a segment of a TG based on a set of node names between which,
in the different tiers, content is requested, and the JSON form is able
to equally represent such multi-tier segments and entire TGs.

<PRE>
/* an example of a tg in JSON, representing a poem, "Tom lvs Liz" with
 * a segmentation thereof into words
 */
tg = { // array of tier names, array of arrays of named arc objects, named-array of nodes
    header: [ title: "A Poem",
       author: "Tom Veatch",
       nTiers: 2,
       read_encoding: "utf-8",  // a default to be minimally used; captures ASCII files. 
       write_encoding: "utf-8", // consider using UTF-32 internally and for writing.
       tiernames: [ "Words", "Sentences" ],
       baseurl:   "https://tomveatch.com/tg/"
       tierlocs:  [ "poem.tg#words", "poem.tg#sentences" ]
    ],
    // p for predecessor, s for successor.
    arctiers: [ // Should arcs be numbered or tiernamed or both? both, consistently, after renumbering.
	// arc names are sortable only within tiers: no total ordering across tiers.
	{   "t0.a0": {txt:"Tom",p:"A",s:"B"},
 	    "t0.a1": {txt:"lvs",p:"B",s:"C"},
	    "t0.a2": {txt:"Liz",p:"C",s:"D"}
	},
	{   
	    "t1.a0": {txt:"Tom lvs Liz",p:"A",s:"D" }
	}
    ],

    // here each node contains a list (one per tier) of preds and
    // successor arcs.  Note that in TGML the nodes do not need to name
    // their P and S arcs, since they may be implicit, and the arcs do
    // that work, but in JSON or other fully-realized data structures the
    // referencing is worked out explicitly since it may be convenient to
    // be able refer either direction between connected arcs and nodes.
    nodes: {
	"A": {p: ["",""],           s: ["t0.a0","t1.a0"] },
	"B": {p: ["t0.a0",""     ], s: ["t0.a1",""     ] },
	"C": {p: ["t0.a1",""     ], s: ["t0.a2",""     ] },
	"D": {p: ["t0.a2","t1.a0"], s: [""     ,""     ] }
    }
}; 
</PRE>
