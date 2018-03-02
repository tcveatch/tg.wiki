# Examples of TGs:

## TGML with Media on the arcs

### Example: A movie represented in the following form:

&nbsp;&nbsp;&nbsp;&nbsp;  \<node id="MovieStart"\>file:movie.mp4\<node id="MovieEnd"\>

is a Document comprising a single tier. Retaining and elaborating that
segmentation, further segmenting it into scenes, one may add to the
above Document a second tier, perhaps in a second file, for example:

\<node id="MovieStart,#credits"\> t=0.0,120.5  
&nbsp;&nbsp;&nbsp;&nbsp; \<node id="#opening"\> t=120.5,240  
&nbsp;&nbsp;&nbsp;&nbsp; \<node id="#development"\> t=240,1440  
&nbsp;&nbsp;&nbsp;&nbsp; \<node id="#denouement"\> t=1440,4000  
&nbsp;&nbsp;&nbsp;&nbsp; \<node id="#closing_credits"\> t=4000,4200  
\<node id="MovieEnd"\>  

Observe how the nodes from the first tier carry over into and remain
consistent in the second tier.  '#x' and 'x#' are convenient notations
intended to refer to a node or boundary on one side or another of
content labelled x.  Further, the times in these arcs are interpreted
within a given context, here, an mp4 file specified on another tier,
which gives the time-pairs meaning as segments containing specific
content.

### Example: An archive of original physical document images

Consider a set of image files enumerated by file name in a
listing file, separated by named \<node\>s.  That would be another
definition for a Document, including some content by reference.

\<node id="#ImageArchive"\>  
&nbsp;&nbsp;&nbsp;&nbsp; \<node id="#1"\>img_001.jpg  
&nbsp;&nbsp;&nbsp;&nbsp; \<node id="#2"\>img_002.jpg  
&nbsp;&nbsp;&nbsp;&nbsp; ..  
\<node id="ImageArchive#"\>  
  
Associated with the ImageArchive Document, one might enumerate as a
more fine-grained Tier a set of bounding boxes, in a certain order, to
be understood as located within the segment's associated image, each
box bounding all the pixels associated with a character glyph.  That
enumeration would be a tier of an elaboration of the previous
ImageArchive Document.

An added tier, drafted by image processing algorithm, corrected by a
human, might be a sequence of character-sized arcs between
character-bounding nodes, this tier representing the transcription of
the imaged page.  Stripped of \<node\> annotations, it is equivalent or
identical to the digitized text of the image.

## TGML with text on the arcs

### Example: a document represented as verse-by-verse and word-by-word tiers. 

Below is an example of TGML with text on the arcs in three tiers.   This represents a Roman-alphabet transliteration of an excerpt of a Sanskrit scripture.  First is given a tier of sentences (Roman_S) from start to finish.
Later, see a pair of tiers making use of the same node sequence with arcs interleaved, for source words in Roman-transliterated Sanskrit (Roman_W) and for translated English words or phrases (with tier name "English"), for corresponding segments/arcs on different tiers between the same nodes.  

\<A name="GG"\>\</A\>\<PRE\>  
\<TGML in="tg.examples.txt#GG"\>  
\<head name="Guru Gita excerpt"\>\</head\>  
\<tier tn=Roman_S type=chunk:sentence,language:sanskrit,charset:utf8\>  
\<node nn="start,0,#GG,#intro\>  
  &nbsp;&nbsp;&nbsp;&nbsp;\<arc P=#intro S=intro# t=Roman_S\>  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; suuta uvaacha  
  &nbsp;&nbsp;&nbsp;&nbsp;\</arc\>  
 \<node nn="intro#, #verse1, #verse1_line1"\>  
&nbsp;&nbsp;&nbsp;&nbsp;  \<arc P=#verse1_line1 S=#verse1_line2 t=Roman_S\>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    kailaasashikhare ramye bhaktisandhaananaayakam  
&nbsp;&nbsp;&nbsp;&nbsp;  \</arc\>  
 \<node nn="#verse1_line2"\>  
&nbsp;&nbsp;&nbsp;&nbsp;  \<arc P=#verse1_line2  S=verse1# t=Roman_S\>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    praNamya paarvatii bhaktyaa shaNkaram paryaprchchhata  
&nbsp;&nbsp;&nbsp;&nbsp;  \</arc\>  
 \<node nn="verse1#,#verse2"\>  
&nbsp;&nbsp;&nbsp;&nbsp;  \<arc #verse2 #verse2_line2 Roman_S\>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   shrii devyuvaacha   
&nbsp;&nbsp;&nbsp;&nbsp;  \</arc\>  
 \<node nn="#verse2_line1"\>  
&nbsp;&nbsp;&nbsp;&nbsp;  \<arc P=#verse2_line1 S=verse2_line1# t=Roman_S\>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    aum namo devadevesha paraatpara jagadguro    
&nbsp;&nbsp;&nbsp;&nbsp;  \</arc\>  
 \<node "verse2_line1#,#verse2_line2"\>  
&nbsp;&nbsp;&nbsp;&nbsp;  \<arc P=#verse2_line2 S=verse2_line2# t=Roman_S\>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    sadaashiva mahaadeva gurudiikshaaM pradehi me    
&nbsp;&nbsp;&nbsp;&nbsp;  \</arc\>  
 \<node nn="verse2_line2#,verse2#,GG#,end,-1"\>  
 \</tier\>  
  
  
\<tier tn=Roman_W type="chunk:word,language:sanskrit,charset:utf8"\>  
\<tier tn=English type="chunk:word,language:english,charset:utf8"\>  
  
  \<node nn="0,start,#GG,#intro"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=start S=1 t=Roman_W\> suuta \</arc\>  
  \<node nn="#intro.1"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=#intro.1 S=intro# t=Roman_W\> uvaacha \</arc\>  
  \<node nn="intro#,#verse1, #verse1_line1, 1"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=1 S=2 t=Roman_W data="kailaasa"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=1 S=2 t=English_W data="Kailas"\>  
  \<node nn=2\>   
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=2 S=3 t=Roman_W data="shikhar"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=2 S=3 t=English data="Mountain"\>  
  \<node nn=3\>   
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=3 S=4 t=Roman_W data="-e"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=3 S=4 t=English data="-near"\>  
  \<node nn=4\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=4 S=5 t=Roman_W data="ramye"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=4 S=5 t=English data="?playing?"\>  
  \<node nn=5\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=5 S=6 t=Roman_W data="bhakti"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=5 S=6 t=English data="devotion"\>  
  \<node nn=6\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=6 S=7 t=Roman_W data="saNdhaana"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=6 S=7 t=English data="union"\>  
  \<node nn=7\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=7 S=8 t=Roman_W data="naayakam"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=7 S=8 t=English data="leader"\>  
  \<node nn="8,verse1_line1#,#verse1_line2"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=8 S=9 t=Roman_W data="praNamya"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=8 S=9 t=English data="having bowed"\>  
  \<node nn=9\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=9 S=10 t=Roman_W data="paarvatii"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=9 S=10 t=English data="Parvati"\>  
  \<node nn=10\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=10 S=11 t=Roman_W data="bhaktyaa"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=10 S=11 t=English data="with devotion"\>  
  \<node nn=11\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=11 S=12 t=Roman_W data="shaNkaraM"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=11 S=12 t=English data="to Shankara"\>  
  \<node nn=12\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=12 S=13 t=Roman_W data="paryprchchhata"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=12 S=13 t=English data="asked"\>  
  \<node nn="13,verse1_line2#, verse1#, #verse2"\>  
&nbsp;&nbsp;&nbsp;&nbsp;    \<arc P=verse1# S=end t=Roman_W\> etc. \</arc\>  
  \<node nn="verse2_line2#, verse2#, GG#, end, -1"\>  
\</tier\>  
\</tier\>  
\</body\>  


##  some ancillary data, dictionary-like

\<dictionary Sanskrit English\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<personal_name suuta Suta\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<verb uvaacha said\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<place_name kailaasa Kailas\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<noun shikhar mountain\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<? -e ??\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<? ramye ??\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<noun bhakti devotion\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<? saNdhaana ??\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<? naayaka ??\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<? -m acc.sg\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<? -M acc.sg\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<verb praNamya having-bowed\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<personal_name paarvatii Parvati\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<? s/N[.*i]/yaa/ with\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<personal_name sha~kara Shankara\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<verb paryaprchchhata asked\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<title shrii Shri\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<noun devi Goddess\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<exclamation aum Om\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<verb namo I-bow\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<noun deva God\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<? N[(.*)(a)/$1esha of-pl.Ns\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<adj para greater\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<?  Adj[(.*)(a)]/$1aat the-most-Adj\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<noun jagat world\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<noun guru teacher\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<adj sadaa auspicious\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<personal_name shiva Shiva\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<adj mahaa great\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<noun diikshaa initiation\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<verb pradehi give\>  
&nbsp;&nbsp;&nbsp;&nbsp;   \<pron me to_me\>  
\</dictionary\>  
