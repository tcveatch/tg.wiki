# TG Data Structures and Code

A TG may also be realized in active computer memory in the form of a
set of populated data structures, created and manipulated in
JavaScript or other implementation language, for client-side or other
processing.  A software library with convenient functions to
read/write/traverse/modify a TG would be helpful.

Sample JS code to create and initialize/serialize various TG data
objects follows:

<PRE>
function At(from[],to[]) { // "At" a span: nodes define start/end within each tier.
    this.p[] = duplicateArray(from[]);
    this.s[] = duplicateArray(to[]);
}

function Arc(label,p,s,content) {
    this.label=label;
    this.p=p;
    this.s=s;
    this.content=content;
    this.writeArc = function() {
	print this.content;// we can assume arcs print only between the nodes they are At
    }
    this.readArc = function() {
	// we should know the previous Node,
	// we should parse through into the next Node, so that we also know that Node.
	// then assign
	label = "t$i.a$j";
	p = prev node label;
	s = succ node label;
	content = read content up to "<node" or EOF,pushing that back into the read buffer;
    }
}

function Node(nodes,label,n,p[],s[]) {
    this.label=label;
    this.p[]=p[];
    this.s[]=s[]; // n elements in these arrays, one for each of TG.docinfo.nTiers tiers.
    this.writeNode = function() {
	print "<node nn=\"label\">";
    }
    this.readNode = function(tierN) {
	// in <n 1>arctxt<n 2>, reading <n 1> we must store it for the following arc,
	// also we might get called for pre-reading <n 2> while setting up that arc.
	// we should pre-parse through into the next Node, so that we also know that Node.
	// Here we have to keep the tier straight
	scanf("<node nn=%s>",label);
	nodes[label].p[tierN] = the previous arc label;
	nodes[label].s[tierN] = the successor arc label;
	// also we don't know where we are in the node array until we pull out the id label,
	// with which we can index to the right node's p[] and s[] properties.
    }
}

function TG(title,author,nTiers) {
    this.arctiers = []; // array of tiers, each being an associative array of arcs
    this.nodes = {};    // associative array of nodes, each with preds/succs for each tier
    this.docinfo = { "doctitle": title,
	       "author": author,
	       "nTiers": nTiers,
	       "encodings": [],
 	       "tiernames": [],
               "tierlocs":  []
    };
    this.specifyTier = function (tierName,tierLoc,tierEncoding) {
	if (tierName === undefined) tierName = "unstructured";
	if (tierLoc === undefined)  tierLoc  = "file:tg.txt";
	if (tierEncoding === undefined)  tierEncoding  = "utf8"; // could map to UTF-32 on read
	this.tiernames.push(tierName);
	this.tierlocs.push(tierLoc);
	this.tierencoding.push(tierEncoding);
    };
    this.copyTier = function(i) {
	nt = this.docinfo.nTiers++;
	at = this.arcTiers[nt] = duplicateArray(this.arcTiers[i]);
	for (n in this.nodes) { n.s.push(""); n.p.push(""); }
	for (a in at) {
	    this.nodes[a.p].s[nt] = a.key; 
	    this.nodes[a.s].p[nt] = a.key;
	}
    };
    this.serialize = function(io) {
	if (io==="read") {
	    baseTier = empty(this.nodes)?true:false;
	    for (i=0;i<this.docinfo.nTiers;i++) {
		open the tierLoc for reading as tierEncoding,
		ok=ok&&n=readNode(); // expect <node nn="$nn">
		if (ok && baseTier) { this.firstNode = n; }
		while (ok) {
		    ok=ok&&readArc(); // expect any text until <node nn="$nn">
		    ok=ok&&n=readNode(); // expect any text until <node nn="$nn">
		}
		if (ok && baseTier) { this.lastNode = n; }
		// confirm the final node is the global final node.
	    }
	} else { // assume io==="write"
	    writeDocInfo(this.docinfo);
	    for (i=0;i<this.docinfo.nTiers;i++) {
		open the tierLoc[i] for writing as tierEncoding[i],
		arcaa = this.arcTiers[i];
		nodes = this.nodes;
		nn=this.firstNode; // node name
		writeNode(this.nodes.nn);
		while (ok && an=this.nodes.nn.s[i]) { // node has a successor in this tier.
		    ok = ok && arcaa.an && nn = arcaa.an.s;
		    ok = ok &&  writeArc(arcaa.an);
		    ok = ok && writeNode(nodes.nn);
		}
	    }
	    if (nn === this.lastNode) { print("All is good. ran out of arcs at the end.\n"); }
	    else { print("Error, last node name " + nn + "!=" + this.lastNode + ".\n"); }
	}
    }
    
    }
}

function writeDocInfo(docinfo) {
    write to output file
	    '<tg title="'
		. i.doctitle . '" author="'
		. i.author . '" nTiers='
	        . i.nTiers . ' encodings="'
	        . i.encodings.join(',') . '" tiernames="'
	        . i.tiernames.join(',') . '" tierlocs="'
	        . i.tierlocs.join(',') . '">\n'
	    ;
};
</PRE>

It would be convenient, certainly, to have JS code that reads/writes
TGML, JSON, and SQL, such that a TG in any one format can be converted
into any other, and back again, and such code can be tested by making
sure the information and structure survive transcoding in each
direction.