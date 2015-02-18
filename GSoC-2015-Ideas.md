See also: GSoc Instructions  

org id: agora-voting  
org name: Agora Voting
  
organization description:

Agora Voting is a project aim to develop an open source voting software that allows any organization to carry out secure, flexible, transparent and cost-effective electoral processes. Agora Voting is a project that started as "Agora Ciudadana" (Citizens Agora) in the spanish Internet Party as of 2009. Afterwards, the developers decided to separate the project and make it independent from the political party, for the project to work autonomously as a general purpose voting system so that other organizations could use it.  In 2013 Agora Voting was used in the spanish congress via the "Baldovi seat initiative" and by the spanish political party Podemos for their internal electoral processes and primaries. The largest voting held with Agora Voting saw more than 115k voters. In 2014 a startup called Agora Voting SL was also created by the main developers of the project.

tags: agora-voting, security, democracy, electronic voting  

main license: GPLv2  

Main mailing list:  

https://groups.google.com/forum/#!forum/agora-voting   

org website   

http://agoravoting.org/  

public IRC channel:   

https://github.com/agoravoting/agora-core-view/wiki/Agora-Voting-IRC-Channel  

Feed URL:  

Twitter URL: https://twitter.com/agoravoting  

Google+ URL:  

Blog page: https://blog.agoravoting.org/  

Facebook URL: https://www.facebook.com/AgoraVoting  

# Guidelines for students  

These ideas were contributed by our developers and users. They are sometimes vague or incomplete. If you wish to submit a proposal based on these ideas, you may wish to contact the developers and find out more about the particular suggestion you're looking at. You can learn more on how to participate on Google Summer of code on the [GSoC Instructions](https://github.com/agoravoting/agora-core-view/wiki/GSoc-Instructions) wiki page.

Being accepted as a Google Summer of Code student is quite competitive. Accepted students typically have  researched the technologies of their proposed project and have been contact with potential mentors. Simply copying and pasting an idea here will not work. On the other hand, creating a completely new idea without first consulting potential mentors is unlikely to work out.

If there is no specific contact given you can ask questions on the Agora Voting [mailing list agora-voting@googlegroups.com](https://groups.google.com/forum/#!forum/agora-voting) or the [IRC Channel](https://github.com/agoravoting/agora-core-view/wiki/Agora-Voting-IRC-Channel).

# Adding a Proposal

Follow the template of other proposals!  

### Project: Something you want to do
**Brief explanation:**   
**Expected results:**  
**Dependencies**  
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  

# Software  

This is a list of the most software modules that compose Agora Voting.  

### authapi

The [authapi](https://github.com/agoravoting/authapi)  is an isolated server-side component that provides authentication and authorization primitives. It's is completely decoupled from agora-core, and it's ignorant of concepts like "election", "vote" or "agora", even though its primarily developed with Agora voting use-case in mind. It can be used for other services, completely unrelated to elections. Authorization is provided using an Access Control Lists (ACLs) mechanism. The technology behind the AuthApi is python3+django

### agora-core-view  

[agora-core-view](https://github.com/agoravoting/agora-core-view) contais the whole interface for agora v3, and it's developed with Javascript/AngularJS. 

### agora-elections

[agora-elections](https://github.com/agoravoting/agora_elections)  is the ballot box, receives encrypted votes from agora-core-view and stores. agora-elections is also used to create and start elections, tally calling to the director Authority and publishing the results. agora-elections is written in Scala.

### verificatum

[verificatum](http://verificatum.org/) is the mathematical part, it's written in Java by the cryptographer Douglas Wikström and does the voting tally and all criptographic stuff. verificatum is an [open source](https://github.com/agoravoting/verificatum) library that implements a [mix-net](http://en.wikipedia.org/wiki/Mix_network). This library was used in the 2013 Norwegian parliamentary election. Agora Voting currently uses this mix-net.

### election-orchestra  

[election-orchestra](https://github.com/agoravoting/election-orchestra) orchestrates the authorities servers to create election public-keys and performs the tallying using [verificatum](https://github.com/agoravoting/verificatum) for the mix-net and [frestq](https://github.com/agoravoting/frestq) for the communication and orchestration of tasks. election-orchestra is developed with Python.

### agora-results

[agora-results](https://github.com/agoravoting/agora-results) processes a tally and given a pipeline it modifies the results. This is useful for example to post-process a tally to:

* resolve tie-breaks (there can be many different algorithms to do that)
* apply egalitarian criteria for men and women (sometimes this is even legaly mandated)
* sort the winners of stv (which by default doesn't sort winners, just elect them)
* other complex post-processing, like using the result of question 1 to select the first winner and then using the results of question 2 to sort the rest of the winners

This software is developed with Python.

### agora-airgap

[agora-airgap](https://github.com/agoravoting/agora-airgap) allows you to audit a spoiled ballot from Agora Voting. It implements the 'cast or cancel' procedure described on the paper ["Ballot Casting Assurance via Voter-Initiated Poll Station Auditing"](https://www.usenix.org/legacy/event/evt07/tech/full_papers/benaloh/benaloh.pdf) by Josh Benaloh. It also contains a tool to encrypt the vote within the command line, so that you can create the ballot inside an airgap computer. It is developed with C++.

### agora-verifier

[agora-verifier](https://github.com/agoravoting/agora-verifier) performs tally and cryptographic verification of the election process, including key generation, shuffling and joint-decryption, using the verificatum library. It is developed with Scala.

#   Ideas

The following list of ideas is ordered from Easy to Hard.

### Project: nixOS packages
**Brief explanation:** Software deployment can be messy. Different versions of each software module, software upgrades and rollbacks while doing testing and configuration changes make things difficult.   

Nix is a a purely-functional package manager. Using [NixOs](https://nixos.org/) stateless approach for Agora Voting would allow for [deterministic builds and packaging, an easier deployment, atomic upgrades and rollbacks](http://gfxmonk.net/2015/01/03/nixos-and-stateless-deployment.html) while maintaining older versions of the software. It could also be integrated with ansible.  

The idea is to create Nix packages for the election authorities that do the tally using election-orchestra and the main server backend (agora-core-view) and virtual ballot box(agora-elections). The use of the functional stateless approach would allow for an easier deployment of election authorities for any organization that wants to use Agora Voting and deterministic builds that allow to check that the deployment is correct.
**Expected results:** Nix packages of agora-core-view, agora-elections and election-orchestra, integration of the NixOs with the agora-dev-box project  
**Dependencies**  [agora-core-view](https://github.com/agoravoting/agora-core-view), [agora-elections](https://github.com/agoravoting/agora_elections), [election orchestra](https://github.com/agoravoting/election-orchestra)  
**Knowledge Prerequisite:** Previous experience use of packaging systems and perhaps creation of packages for a packaging system, and basic knowledge of Linux  
**Difficulty** Easy  
**Mentor:**  Félix Robles  (felrobelv AT gmail DOT com)   
 
### Project: seL4
**Brief explanation:** Agora Voting puts the enphasis on secure and verifiable votings. The agora-audit tool that is part of agora-airgap is used to [audit a spoiled ballot](https://www.usenix.org/legacy/event/evt07/tech/full_papers/benaloh/benaloh.pdf) with the 'cast or cancel' procedure. When you are about to emit your vote, you are given the option to spoil the ballot, in which case the auditable ballot is shown to the user. This auditable ballot can be audited on another secure computer using the agora-audit tool.

The idea is to enable the setup of a secure computer for using the agora audit tool developing a number of scripts to build, install and configure agora-audit (which is part of agora-airgap) on seL4. seL4 is an OS that is proved secure in a very strong sense by using [formal verification](http://sel4.systems/FAQ/#verif), and therefore using agora-audit on seL4 would achieve the objective of running it on a secure computer.  
**Expected results:** Scripts that allow to compile and execute agora-airgap on seL4  
**Dependencies** [agora-airgap](https://github.com/agoravoting/agora-airgap)   
**Knowledge Prerequisite:** some knowledge of C++, some experience with Makefiles would prove useful to compile agora-airgap, and Bash or Python for the scripting  
**Difficulty** Easy  
**Mentor:**  Félix Robles  (felrobelv AT gmail DOT com)  

### Project: mobile-app  
**Brief explanation:** The present way of voting with a mobile phone is via a webpage. The javascript code of that webpage could be used to create an android or iOs app.  There are different approaches to create an App from javascript code, for example for Android you could use [Webview](http://developer.android.com/reference/android/webkit/WebView.html) to display a webpage, [PhoneGap](http://phonegap.com/) allows you to create html/javascript-based multiplatform mobile Apps, and [Rhino](http://en.wikipedia.org/wiki/Rhino_%28JavaScript_engine%29) is a javascript engine written in Java.
**Expected results:**  An android app to vote.  
**Dependencies** [agora-core-view](https://github.com/agoravoting/agora-core-view)  
**Knowledge Prerequisite:** Some knowledge of Javascript and/or previous experience with creating some App for Android or iOs would be advisable  
**Difficulty** Easy  
**Mentor:**  Daniel García (danigm AT agoravoting DOT com) 

### Project: add more voting systems and authentication methods  
**Brief explanation:** New voting systems and authentication methods can be added. Possible voting systems: Condorcet voting, STV (Single Transferable Vote), SNTV (Single Non-Transferable Vote), Borda count, Bucklin system, Coombs method, Approval voting. Possible authentication methods: DNI (spanish national electronic identity card), FNMT (spanish government's certificate), multiple at once, etc  

Agora Voting is quite modular now so in order to add a new voting (counting) system or to add a new authentication method you would only to modify one or two projects. The voting system would be added into agora-results, which translates the votes each option received into the results (the seats each option received). To add a new voting system agora-core-view would also need to be modified, but only to add the name of the new voting system to the dropdown list of voting systems for an election. 

To add a new authentication method only authapi needs to be modified. Authapi is designed to be [easy to add new python modules](https://github.com/agoravoting/authapi/blob/master/Development.md) for the new authentication methods.
**Expected results:**  New voting systems and/or authentication methods added to Agora Voting  
**Dependencies** [authapi](https://github.com/agoravoting/authapi),[agora-results](https://github.com/agoravoting/agora-results), [agora-core-view](https://github.com/agoravoting/agora-core-view)  
**Knowledge Prerequisite:** Python would be used for adding new authentication methods (authapi). Adding new voting systems needs the use of Python for agora-results and just a bit of Javascript on agora-core-view    
**Difficulty** Easy  
**Mentor:**  Daniel García (danigm AT agoravoting DOT com)  

### Project: new options added on an on-going election  
**Brief explanation:** In our experience it is often that organizations need to add new options that they forgot to add on an on-going election. Right now this is done manually, the idea is  to implement an interface to make this option easier.  

Agora-core-view is the backend that serves the webpages, including the election admin webpages and therefore the web interface would be created there. Administration of the database is done via agora-elections so agora-elections would receive the command to add new voting options to the on-going election's db.  
**Expected results:** The possibility to add a new voting option on an on-going election through an interface served by agora-core-view, being the command accepted and processed by agora-elections  
**Dependencies** [agora-elections](https://github.com/agoravoting/agora_elections), [agora-core-view](https://github.com/agoravoting/agora-core-view)   
**Knowledge Prerequisite:** Javascript for the web interface in agora-core-view and Scala for the db update in agora-elections  
**Difficulty** Easy  
**Mentor:**  Félix Robles  (felrobelv AT gmail DOT com)   

### Project: election-orchestra substitute  
**Brief explanation:** The [election-orchestra](https://github.com/agoravoting/election-orchestra) replacement would work in a similar way: it would be installed in a number of different servers which are the authorities for a given election. It receives as input all the encrypted ballots and the output is the number of votes each option has received, which is the tally. The software does all the intermediate steps, which involves communication between the different authorities, a number of different re-encryptions of the ballots, and the publishing of each intermediate step for them to be auditable. The tally process starts with a call from agora-elections. 

election-orchestra needs to hard-code one authority/server as the director of the tally process, the replacement software would use a distributed/polling algorithm to determine which authority will be the director of the tally process. The software should probably be developed with Java or Scala as the mix-net library Verificatum is written in Java.  
**Expected results:**  An election tally orchestration software that allows any authority to be the director of the tally process.  
**Dependencies**  [verificatum](https://github.com/agoravoting/verificatum) [election-orchestra],(https://github.com/agoravoting/election-orchestra)   
**Knowledge Prerequisite:**  Knowledge of Java or Scala, understanding of communication protocols  
**Difficulty**  Medium  
**Mentor:**  Félix Robles  (felrobelv AT gmail DOT com)  

### Project: open hardware (FPGA etc)/software voting machine  
**Brief explanation:** As of now there are two ways of generating a vote: through the web with a javascript based software and with the command line program Agora Airgap. The idea would be to integrate the Agora Airgap software in an open hardware computer, like an OpenRISC FPGA-based computer, and make a simple graphic interface to vote.   
- agora audit nada más o cabina de votación?
**Expected results:** A voting machine using Agora Airgap as a library, a simple graphic interface, and an OpenRISC FPGA-based airgap computer.  
**Dependencies** [agora-airgap](https://github.com/agoravoting/agora-airgap)  
**Knowledge Prerequisite:**  C++ language, probably python for the interface, GNU/Linux OS  
**Difficulty** Medium  
**Mentor:**  Félix Robles  (felrobelv AT gmail DOT com)  

### Project: all-our-ideas kind of voting  
**Brief explanation:** Add a pair-wise comparison voting system, like in the [all-our-ideas](http://www.allourideas.org/) webpage. Both the backend and frontend would need to be modified, as well as the tally module.  
**Expected results:** A pairwise voting system as an option in Agora Voting  
**Dependencies** [agora-core-view](https://github.com/agoravoting/agora-core-view), [agora-verifier](https://github.com/agoravoting/agora-verifier), [agora-elections](https://github.com/agoravoting/agora_elections), [agora-results](https://github.com/agoravoting/agora-results)  
**Knowledge Prerequisite:** Scala, Javascript, Python  
**Difficulty** Medium  
**Mentor:**   Félix Robles  (felrobelv AT gmail DOT com)   


### Project: Multiple servers as a distributed ballot-box  
**Brief explanation:** As of now only one server of agora-elections can receive the ballots for a given election. The idea is to implement a new version where different servers or authorities can collect the ballots. This project could be related to the "dispute-freeness" project because it could also be implemented with votes signed by the server and the client and with an auditable immutable log with a merkle tree.    
**Expected results:** A distributed version of agora-elections that allows different servers to securely collect ballots.  
**Dependencies** [agora elections](https://github.com/agoravoting/agora_elections)     
**Knowledge Prerequisite:** Understanding of public key cryptographic and communication systems, and Java/Scala or Python depending on implementation   
**Difficulty**  Hard  
**Mentor:**   Daniel García (danigm AT agoravoting DOT com)  

### Project: Improve verifiability / dispute-freeness  
**Brief explanation:** After a ballot is cast in the ballot box, you can personally verify that your ballot is in the tally. But even if you can personally know that your vote is not in the tally, you cannot demonstrate it to other people. Dispute-freeness would mean that everybody can check that everybody else's ballots were actually emitted by them.  
**Expected results:**  
* votes signed by the ballotbox server, with external timestamp server signature  
* votes signed by the client with anonymous credential  
* client credentials/votes revocation lists (signed by ballotbox server) 
  
**Dependencies**  [agora-elections](https://github.com/agoravoting/agora_elections), [agora-core-view](https://github.com/agoravoting/agora-core-view), [election orchestra](https://github.com/agoravoting/election-orchestra), [agora-airgap](https://github.com/agoravoting/agora-airgap), [authapi](https://github.com/agoravoting/authapi), [agora-verifier](https://github.com/agoravoting/agora-verifier)  
**Knowledge Prerequisite:**  Understanding of public key cryptographic systems, Java, Python, Javascript, C++   
**Difficulty** Hard  
**Mentor:**  Félix Robles  (felrobelv AT gmail DOT com)   

### Project: vote delegation support  
**Brief explanation:**  Agora Voting v3 doesn't have vote delegation support yet, but the secure voting scheme allows vote delegation and v2 had vote delegation support.  

Adding vote delegation support is not trivial because it involves modifications in several modules of Agora Voting. At the conceptual/tally level, adding vote delegation support means that for each election there will be two different votings and tallys, [this article explains how it works](https://blog.agoravoting.org/index.php/2013/01/03/agora-a-virtual-parliament/). Therefore [election-orchestra](https://github.com/agoravoting/election-orchestra) would need to do two tallys for that election.

Also, [agora-core-view](https://github.com/agoravoting/agora-core-view) would need to be modified to add the interface to delegate into someone, the option for each user to become a delegate themselves (actually, a user could create a number of different delegate profiles), and the option for election admins to allow vote delegation. Moreover, [agora-elections](https://github.com/agoravoting/agora_elections) would need to be modified to accept delegated elections, to create delegated elections in the db and to call election-orchestra for each tally. [agora-results](https://github.com/agoravoting/agora-results) would need to be modified to be able to merge both tallies and produce the final count for the election. [agora-verifier](https://github.com/agoravoting/agora-verifier) would need to be modified to verify that count.  
 
**Expected results:**  The option of vote delegation for a given election on Agora Voting v3
**Dependencies**  [agora-core-view](https://github.com/agoravoting/agora-core-view), [election-orchestra](https://github.com/agoravoting/election-orchestra), [agora-elections](https://github.com/agoravoting/agora_elections), [agora-results](https://github.com/agoravoting/agora-results), [agora-verifier](https://github.com/agoravoting/agora-verifier)
**Knowledge Prerequisite:** Javascript, Python, Bash, Scala  
**Difficulty**  Hard (the two mentors would collaborate in the development)  
**Mentors:**  Daniel García (danigm AT agoravoting DOT com),   Félix Robles  (felrobelv AT gmail DOT com)

### Project: use another mixnet  
**Brief explanation:** [Verificatum](https://github.com/agoravoting/verificatum) is the mixnet implementation that Agora Voting uses, but the open source development of Verificatum has been discontinued by its main developer. The idea would be to replace the use of Verificatum with another existing and maintained mixnet implementation, like [unicrypt](https://github.com/bfh-evg/unicrypt) and [ximix](https://github.com/cwgit/ximix)  
**Expected results:** Agora Voting using a mix-net other than Verificatum  
**Dependencies**  [agora-core-view](https://github.com/agoravoting/agora-core-view), [election orchestra](https://github.com/agoravoting/election-orchestra), [authapi](https://github.com/agoravoting/authapi), [agora-verifier](https://github.com/agoravoting/agora-verifier)  
**Knowledge Prerequisite:** Java, Python, Javascript, understanding of public key cryptography infrastructure  
**Difficulty** Hard  
**Mentor:**  Félix Robles  (felrobelv AT gmail DOT com)  