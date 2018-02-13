A well-formed Translation Graph or "Document" is an 5-tuple
{C,Types,Tiers,N,A,L} with C, a set of (document names or) classes;
Types, a set of (tier or data) types; Tiers, a set of tiers; N, a set
of contentless nodes, and A, a set of labelled arcs; and L, a set of
labels.

Classes are the title and other names and properties of the document
or its tiers.  A document has at least one class, its name or title. A
tier inherits the classes of the document of which it is a part but
may have classes of its own.  A set of classes applying to tiers can
show the hierarchy or other structure of relationships among related
but different documents, such as different translations, recieved
versions, renditions.  Unlike the Annotation Graph formalism, here it
is not required that one tier represent the unique primary document.
If two or more tiers share a given class (and all within a TG share
its name class), the nodes shared by the tiers represent the
sequential structure of that shared class.  A hierarchy of classes
and their progressively refined segmentations emerges from this.

Types are the data types and perhaps methods of access or display
associated with a tier, for example, 'Roman alphabet encoded Words in
Hindi' or Roman_sentences or youtube video segments, etc.  A type of a
tier applies to the content of every arc in that tier.

Contentless Nodes and optionally content-bearing Arcs are vertexes and
edges of a directed acyclic graph comprising the document.

A document has a single first node and a single last node, which are
the first and last nodes of every tier.  (Thus, each Tier exhausts,
or is the same length as, the entire document.)

A document contains one or more tiers.  Each tier comprises a subset
of the nodes and of the arcs, with the constraint that within a tier
there is a unique total ordering of all nodes in the tier from first
to last.

Every Arc links a single predecessor node to a single successor node.
The content of each Arc is an empty or non-empty Label or string,
which may contain arbitrary data.

Every Tier contains a single path of alternating nodes and arcs from
the first to the last node: No branching within Tiers.  (This
constraint may prove impractical and be removed later, but seems
helpful to begin with, for reasoning about TGs.  Obviously this is not
a minimized graph structure, which implementations may potentially
derive.)

It follows that within a Tier, the number of Nodes minus one is the
number of Arcs. 
