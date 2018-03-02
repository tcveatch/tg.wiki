### Summary:
  * A TGML document defines a TG and comprises one or more text
    files each containing a header, and one or more tiers within
    optional \<TGML>..\</TGML\> tags.
  * Classes are specified in \<head class="..."\> tags.
  * A tier and its types are specified in \<tier type=".."\>..\</tier\> tags.
  * Nodes within a tier are enumerated with \<node..\>tags.
  * Arcs within a tier are enumerated with \<arc..\>..\</arc\> tag pairs.
  * Labels are simply the content arcs between \<arc\>..\</arc\> tag pairs.

### Discussion:

  The "in" specified in a \<TGML in=".."\> tag is used to specify the
  list of file names or URIs that the TG is to be found in.  A
  wellformed TG can incorporate a pre-existing TG without modifying
  the latter by specifying the latter's file name, along with its own
  file name in the in=".." tag specifier (a comma separated list of
  file names).  In parsing a TG from TGML starting from a given file,
  the list of files it is in is expanded by unification with other
  in=".."  tags in the various files referenced, starting with the
  initial file. If inconsistency of naming or segmentation is
  discovered, an error should be thrown and the inconsistency fixed by
  the author(s).
  
  Headers specify the classes of the document. The headers of a single
  TG, which may be distributed tier by tier across multiple TGML
  files, must all share the document name/title/id and may share or
  not share other document classes.  Headers may also refer to other
  files in the TG.  A TG file without them is interpreted with two
  default classes: first the document title class, which defaults to
  the file name itself, and second the document author class, which
  defaults to the file owner's user name, if one is provided by the
  operating system, or "anonymous" if not.  A header is specified by a
  single \<header ..\> tag with an optional \</header\> tag.  class=".."
  may be specified within the header tag, where .. is a
  comma-separated list of key:value pairs, where each key defines a
  kind of classification of the document, and the associated value
  defines the particular classification of that kind.
  
  Each tier specifies one or more types applicable to the entire tier,
  followed by a tier body.

  Multiple tiers may be specified overlappingly ("simultaneously")
  with multiple mutually including initial and final \<tier..\> and
  \</tier\> tags so long as the tier bodies use all the same nodes in
  the same order, and there is one arc for each tier linking each
  adjacent pair of nodes. (T T N A A N A A N A A /T /T suggests the
  pattern.)
  
  If \<tier..\>..\</tier\> tags are not found, then the entire file
  remainder is considered as a single tier with tier name tn=0.  If no
  type is specified explicitly in a \<tier type="..."\> tag, then
  type="ref:auto,charset:utf-8" is inferred.

    Note: ref:auto is intended to mean that the data in the label,
        instead of being interpretable as references to other things,
        simply refers to itself, or is auto-referential.  This is a
        fancy way of saying the characters represent themselves; the
        text represents itself; the content is automatically there;
        you don't need to get it from somewhere else that the content
        references.  If instantiated by a program that goes and gets
        the content referred to by the data in an arc, well, that
        program can simply stick in the very content itself, as the
        referenced data.

  Other tier types may guide the interpretation of arc content.  For
  example, ref:http means the arc content is a URI concatenatable with
  http:// to create a URL which when accessed will deliver the content
  to be inserted for that arc.  Similarly, ref:file means the arc
  content is a file name.

     Note: an example referring to http://youtube.com/aaaaaaaa is:

       <tier type="ref:http"><node>youtube.com/aaaaaaaa<node></tier>

  The tn of a tier is its name, which may be a number, which is
  identically given in all the arcs of the tier.

  The tier body is a first node (if absent, then <node nn=0> is
  inferred, though nn can be any string) followed by a sequence of
  optionally content-bearing arcs marked for that tier, and
  contentless nodes possibly also occurring in other tiers, ending
  with a last node.

    Note: If unnamed the last node is named -1 by default.  -1 is
        used because the largest integer of a given unsigned numeric
        data type is often a bit pattern that means -1 in the
        corresponding signed numeric data type.)

    Note: node names are strings and may contain numeric strings.  A
        naming convention uses the linguistic boundary symbol, #,
        before or after the name of an adjacent arc.  Thus #a1 is the
        node preceding arc a1, while a1# is the node after arc a1.

  Thus a plain text file without any tags for TGML, header, tier,
  nodes, or arcs is equivalent to the following explicit markup, with
  $variables reconstituted in the obvious way.
  
  \<TGML in="$filename.txt"\>
   \<header class="title:$filename.txt,author:$username"\>
   \<tier tn=0 type="ref:auto,charset:utf-8,sep:''"\>
    \<node nn=0\>
    \<arc t=0 P=0 S=-1\>
     $file_contents
    \</arc\>
    \<node nn=-1\>
   \</tier\>
  \</TGML\>
  
  Each node is a <node> tag with optional node name, nn=".." item(s)
  giving the node's name(s), each of which is unique within the entire
  document.  No </node> is expected (will be ignored), since nodes
  span no content.  If nn=".." is not given, a parsing system will
  construct a unique node name string, and no segmentation boundary
  shared across tiers at that point is implied.  Nodes on different
  tiers with the same name are the same node; that is, shared naming
  of nodes across tiers is the way shared segmentation is encoded.  If
  no shared node name is explicitly given, no sharing is to be
  inferred; whereas, if a node name appears in two tiers, then the
  arcs after it and the arcs before it in those tiers share an
  alignment of preceding or following segmentation boundaries,
  respectively.  Nodes may be named by numbers or string names,
  including multiple comma-separated names.  Consistent renaming of
  nodes preserves the shared segmentation structure, but might
  obliterate theoretical distinctions: One or another linguistic
  theory may demand specific multiple segmentation namings such as
  word boundary, sentence boundary, etc.  Although the constellation
  of segmentation points organizing all the content in all the tiers
  would remain constant under a node renaming operation, the
  significance of a node as both sentence boundary and word boundary,
  for example, could be lost unless the node name retained that
  information, as exemplified in \<node nn="#w25,#s3"\>, which would be
  a way to name a node that precedes word 25 and at the same time
  sentence 3.  If a node has multiple names, which may show up
  independently in various tiers, that node is the same node no matter
  its name.  If it has been declared to have multiple names by those
  names occurring, comma-separated in a node name string, those
  different node names for it are simply synonyms from the perspective
  of TGML node structure; the node named is a single node. 

  A node may have any number of predecessor and successor arcs, up to
  the number of tiers, (in case it is shared across all the tiers),
  except the start and end nodes have zero predecessors and successors
  respectively.  A live data structure may deterministically construct
  a list of the predecessor or successor arcs of a node but in TGML
  the association of arc with node is done on the arc where the
  association is one to one, by the labelling of P and S nodes in
  arcs.
  
  Each arc must have one P (predecessor) and one S (successor) node,
  and lives on one or more tier(s) as named by the tier name tn="..", and
  may have zero or more arc names, where each arc name must be unique
  within the tier.  An arc may be given in an implicit or explicit
  form. An arc may be re-used on another tier by adding the other tier
  name to the arc.

  There are some subclasses of arcs: implicit, explicit, referring, 
  derived (by merging not split), and empty arcs.

* An implicit arc is an arc constructed during the parsing of a TGML
  Tier upon encountering one node followed by arbitrary content,
  comprising zero or more characters of text, followed by another
  node: the Arc is constructed to receive a unique, created name or
  number; its tier is the one being parsed; its predecessor and
  successor are the preceding and succeeding nodes; and its content is
  the content occurring between the nodes.

* An explicit arc, by contrast, is defined with explicit information
  elements in an <arc> tag, and may or may not be given in the text of
  the file in the order implied by the P and S node names in the
  explicit tag, which override the textual ordering.  The tier name if
  unspecified within an explicit arc defaults to the tn of the enclosing
  <tier>..</tier>.

* A referring arc, A, is an arc which has the information in it needed
  to replace it with a dereferenced arc or arc/node sequence, whose
  content is defined as the join of the contents of a sequence of arcs
  between A's start node, #A, and end nodes, A#, on another compatible
  tier which also shares A's start and end nodes.  It refers to the
  content by tier and node names, thus:
  
  \<arc tn=$thist an=$thisa fromt=$tiername joinc=',' P=$P S=$S\>\</arc\>

  If joinc is '' or unspecified, then the arcs from $P to $S are
  copied into the referring/receiving tier, using the same nodes. If
  joinc is specified as a nonempty string, then a single arc replaces
  A. The literal construction of the arc's contents seems entirely
  optional; a constructor would insert the join, using the joinc
  string, of the contents of the other tier's arcs from #A to A# into
  a replacement arc with the same name, tier, predecessor and
  successor nodes.
  
  Therefore, to edit parts of a document into a different order, just
  create a new tier with referring arcs for the moved sections, which
  can be deferenced from the arcs in the un-reordered tier.  This lets
  you skip creating an entire copy; a little indexing data does the
  whole job. 
 
* A (merger-) derived arc is an arc derived by algorithm from a
  sequence of arcs on a named (source) tier spanning from the derived
  arc's start node and its end node which nodes of course need to be
  on both tiers. Exemplified as:

  \<arc t=$derivedtier P=$P S=$S fromt=$sourcetier by="join(' ')"\>\</arc\>

  This asserts that in the $derivedtier, the contents of the
  $sourcetier would be taken between the same nodes, all the
  intermediate nodes removed and their arc labels joined into a single
  arc label string by a join() operation on space.  (joinc=" " could
  replace the requirement of a JavaScript integration here implied by
  by="join(' ')".)

------ Start Footnote: ------
A merging derivation is one kind of thing, a splitting
derivation another. fromt=$tn and by=$function provide for merging
derivation from a sequence of arcs to a single merged arc.  A
splitting derivation process might be expressed in code by telling the
code to take a given tier and make another derived from it by
splitting it, say, on space, or end of sentence or using a
morphological analyser to split on morpheme boundaries, etc.  The
space of such algorithms includes as subsets the space of
morphological analysis, syntactic parsing, and as such cannot be
expected to be simple, though "split on space" is simple enough that
TGML could imaginably, though non-transparently, be twisted into a
form that it could do something like this:
  
     \<node nn=100\>
     `generate_arcs_and_nodes(fromt,100,101,"a100.","n100.")`
     \<node nn=101\>

If TGML were extended to understand backquotes as execution contexts
and arbitrary function calls, such as what a JavaScript integration
might provide, then a TGML parsing system could look at tier fromt
from node fromnode (here, 100) to node tonode(here, 101) constructing
nodes and arcs to go into the current tier with names constructed by
prepending arcnameprefix (here "a100.") to arc names 0,1, .. and
prepending nodenameprefix (here "n100.") to node names 0,1, ..  and
with arc contents constructed by whatever algorithm is given in the
generate_arcs_and_nodes() function.  That way a seemingly adjacent
pair of nodes can be specified to have a sequence of arcs and nodes
between them, generated by a splitting process from the data in the
other tier between those nodes.  It could be as simple as split(" ")
to divide the content up based on space characters, but I say just
write a simple segmenter in that case, and keep it out of the TGML
definition.  For now.

------ End Footnote: ------

* Finally, an empty arc may also be useful especially in partial
  translations/annotations.  Thus,

  \<tier type="Veatch Comments"\>\<node nn=10\>blablabla\<node nn=11\>\</tier\>

  may be filled in with empty (contentless) arcs between start and end
  nodes and the given annotation (i.e., from 0 to 10 and 11 to -1).
  This lets us maintain the concept that every tier shares the same
  start and end nodes, if only trivially and by courtesy since the
  non-empty content of the tier is in the middle somewhere.  A
  different specification for TGs might instead enable tiers to start
  and end in the middle and not share the requirement of
  document-global start and end nodes.  We can wait to see if that
  would be better or not; for now we have a way to do something
  roughly equivalent, and indeed more general since empty arcs after
  all can be interior arcs as well as initial & final arcs in a tier.
  Also if a tier can start and end anywhere, then a simple lookup is
  turned into a potentially large search problem.

Further work:
  
  TGML being a file format, it would be convenient to have a parser to
  verify, and possibly (offer to) correct, the required properties of
  a well-formed, valid TGML file.  For example, if two arcs claim the
  same tier and the same predecessor node, there is an error, since
  each tier is a single sequence of arcs and nodes.  A TGML editor
  could be written perhaps as an EMACS mode or perhaps within a web
  browser.
