TGs in the Database world have a life cycle.  A set of tables are
constructed following the structure below.  Raw files or TGML encoded
TGs in files may be parsed and INSERTED into the TG tables.  UIs may
call for, as well as modify and update, or delete, data from the TG
tables via SELECT, JOIN, SORT, etc. operations.  Typically there will
be a server-side SQL engine taking requests from a client UI, making
the appropriate SELECT requests, packaging up the results as JSON, and
sending that to the client for display, reference, editing, etc. As
worked on, a TG may develop more and more tiers.

Language and translation resource data can be derived from TG data and
provided to support the learner; SQL structures and protocols for this
are closely related and needed.

SQL TABLE structure for representing a set of TGs follows:

# --------------------  
# TABLES  
#	MEMBERS  
# --------------------  
CREATE TABLE IF NOT EXISTS docs   
 	id: integer primary key  
	name: text  
	author: text  
	URL: text  
	// content: text  NONOJESUS  
	// checksum: text (MD5 of content)  
	  
classes // (can name/classify docs and tiers with this as also via name/author, types, etc.)  
	// This creates a classification structure within the tiers of the document.  
	id: integer primary key  
	doc_id: integer foreign key to docs(id)  
	tier_id: integer foreign key to tiers(id)  // 0 means none, i.e., a doc class  
	key: text (such as "date of publication", or "LG")  
	value: text (such as "February 6, 2018" or "en")  
  
tiers  
	id: integer primary key  
	doc_id: integer foreign key to docs(id)  
  
tiertypes  
	// Specify interpretation and data handling methods for tiers.  
	tier_id: integer foreign key to tiers(id)  
	// type: text // e.g. file http direct mp4 video audio 32khz 16bit  
	key: text  // e.g., method mediatype rate fileformat sourcetier derivationmethod  
	value: text // e.g. http   video     30hz mp4        $tn        lookup(L2,L1,$data)  
  
nodes  
	idx: integer primary key  
	id: text  
 	doc_id: integer foreign key to docs(id)  
	// offset: integer NONOJESUS.  
	// predarcs: NO, derive that from arc information  
	// succarcs: NO, derive that from arc information  
  
 	// A node is not a pointer referring to a text offset,  
	// but an anchor that the content arcs refer to.  Nodes are the  
	// primary data in a TG, along with their sequential  
	// pattern as realized in the structure of arc linkages between them.  
	// Text and content are hung on this primary structure, not the reverse.  
  
arcs  
	id: integer primary key  
	name: text  
	doc_id: integer foreign key to docs(id)  
	tier_id: integer foreign key to tiers(id)  
	pred_id: integer foreign key to nodes(id) // no other arc in the same doc+tier can have the same pred_id  
	succ_id: integer foreign key to nodes(id) // no other arc in the same doc+tier can have the same succ_id  
        data: text (utf-8)  
	       data is parseable according to the arc's tier's types.  
	       It is a sequence of zero or more identifiers encoded as utf8 text  
	       If type is "auto", data is read directly as the sequence of characters themselves.  
	       Or it can be a delimited sequence of references according to  
	       the tier's type, such as id's of lemmas, wordtypes, wordtokens,  
	       or URIs or other references to outside content.  
	       If prefixed with an access method like http: or file: etc.,  
	       and suffixed by access data such as a URI, the method must be  
	       consistent (redundant) with the tier's types.  
  
# ----  a useful SQL table set for processing monolingual language data: ----
  
lemmas -- one row per distinct lexical element (dictionary entry)  
  id  
  pos -- part of speech  
  citation -- orthographic string representing the "citation form" for the lemma  
  ... -- other stuff as needed  
  
wordtypes -- one row per distinct word form or space-separated punctuation string in the corpus  
  id  
  orth -- character string; how this word/punt type appears in text  
  -- the remaining fields apply only to word forms (not free-standing punctuation):  
  lemma_id -- integer foreign key to lemmas(id)  
  type_label -- morphological categorization  
  type_segs -- morphologically segmented rendering of the orthographic form (optional)  
  ... -- other stuff as needed  
  
wordtokens -- one row per space-separated token in the corpus  
  id  
  type_id -- integer foreign key to types(id)  
  doc_id -- integer foreign key to docs(id)  
  seqno -- relative position of the token within the doc  
  prev_punc -- punctuation string (if any) attached at beginning of orthographic word  
  foll_punc -- punctuation string (if any) attached at end of orthographic word  
  
# ----  Multilingual data: ----  
  
Incidentally, dictionary.org provides a protocol for storage and
access of dictionary data.

This section is a placeholder for SQL or other systems for collecting
language translation data from a growing corpus of worked-up TGs into
dictionaries, concordances, references to audio & video, etc.

Citation phonetics and phonology are provided to the learner in
integrated but separate presentation, available any time relative to
the symbols of the script.  Pronunciation tutorials are accessed by a
menu item found by selecting a character in a tier of that language.
Fast speech and dialect phonetics are learned by reading phonological
or citation-form transcripts associated with segmented audio.  Once
the learner sees the words in their strange but given L2 order and
with the grammatical tags plus explanations of the tags, they can put
together the syntax options and interpretations themselves; only a
little explicit instruction might be needed to assert syntax
requirements that aren't obvious from positive examples.

But mainly, the learner uses TGs and TG-derived data resources to
approach L2 through word based learning. (I use "word" loosely.)  A
word in L2 corresponds to a list of words in L1, all those that it has
been translated as.  There may be an inferrable core meaning that
explains the many L1 options, in context; the learner is encouraged to
pull out and remember that core as the meaning of a somewhat
untranslatable L2 word.  A word translation can also include some
grammatical tags like 3rd Person Singular or 3Sg so that the grammar
can be understood.  There may be a bunch of contexts in which it
occurs in L2, in text, audio, and video, which might be of interest
and helpful to the learner to solidify their understanding of its
meaning and usage by seeing it used in various contexts.  A learning
system should keep track of all these different kinds of
correspondences or translation relationships, and be able to present
them effectively at appropriate times, so the learner can integrate
these different kinds of knowledge into their own growing L2
competence.

TG-related software capturing all this would need types for each tier
specifying the tier's language, perhaps as a hierarchy, up to include
language family, and down to include dialect or for that matter
speaker/actor.  We would also like to collect, store, and make
accessible the translations implied by the correspondence of
translation tiers.  If L1 and L2 tiers both contain a given pair of
nodes, then the corresponding content in the two tiers has a
translation relationship.  The minimum corresponding segment pair
would be typically the unit of study.  If words, the correspondence
can be copied into a dictionary store.  If sentences, it might be
useful in building concordances.  In two languages, corresponding
sentences will have different word ordering; the mapping between the
words does not respect ordering.  Thus an interlinear glossed
translation (IGT) at the word level is not commutative; translating
from L2 to L1, the IGT presentation retains the word order of the L2
form, while inserting L1 glosses plus grammatical tags. It could be
worth the effort to build an IGT in one direction but not in the other
direction, and a learner might have to make do.  Constructing a
similar result in the other direction tags L1 not L2 forms, and uses
L1 not L2 word ordering.  If a grammatical tagger is built for each
language, it may then be easy to go both ways.  We have work and
leverage here for linguists, each word translated becomes a dictionary
entry; each dictionary entry becomes an offered translation for each
word to be translated; other summary statistics are also to be
updated, and machine translation and other models depending thereon
periodically recalculated.
