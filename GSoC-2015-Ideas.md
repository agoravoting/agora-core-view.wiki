See also: GSoc Instructions  
  
Focus: security, scalability   
#   Ideas
### IDEA: Something you want to do
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
### Election Orchestra
This software orchestrates the authorities servers to create election public-keys and perform the tallying using verificatum for the mix-net and frestq for the communication and orchestration of tasks. Verificatum is the implementation of a mix-net.  
[Election Orchestra github page](https://github.com/agoravoting/election-orchestra)  
[Verificatum github page](https://github.com/agoravoting/verificatum)  
### frestq  
frestq implements a federated rest task queue. It allows the orchestration of tasks with different peers with no central coordination authority. It's developed in python with flask and sqlalchemy. It uses REST Message Queuing Protocol (RESTQP) for communication of tasks and updates between any two peers.  
[frestq github page](https://github.com/agoravoting/frestq)  
### IDEA: Election Orchestra substitute  
**Brief explanation:** Election Orchestra needs one of the authorities to be the director of the tasks. Search for algorithms that allow any authority to be the director of the orchestration. At the moment only one of the authorities receives the encrypted ballots, but this behavior could be modified so that any authority could receive the ballots.  
**Expected results:**  An election orchestration software that allows any authority to be the director and allows every authority to receive ballots   
**Dependencies**  [frestq](https://github.com/agoravoting/frestq), [Verificatum](https://github.com/agoravoting/verificatum)   
**Knowledge Prerequisite:**  Knowledge of Python, understanding of communication protocols  
**Difficulty**  Medium  
**Mentor:**  Félix Robles  
### improve verifiability / dispute-freeness  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
sign votes by ballotbox server, with external timestamp server signature  
sign votes by client with anonymous credential  
provide client credentials/votes revocation lists (signed by ballotbox server)  
create an auditable immutable log with a merkle tree  
### nixOS  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
deterministic builds and packaging  
more complete deployment  
sentry  
SIEM integration  
email server  
integrated nice backup system  
### sel4
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
end-to-end verifiable tools http://sel4.systems/  sistema de voto 100% verificable. hacer algo con sel4, algo que sea viable en el tiempo en que se propone  
### use another mixnet  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
### open hardware (FPGA etc)/software voting machine  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
### security analysis and improvement of the whole source code  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
### all-our-ideas kind of voting  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
pair-wise comparison  
new options added on an on-going election  
### mobile-app  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
use current javascript app to put it in a packaged app  
### improve usability  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
### add more voting systems, add more authentication methods  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
example list of voting systems in openstv repo  
example auth methods: dni, fnmt, multiple at once, etc  
primaries candidates management  
which would use the api but would be another repository to make things modular  
### vote delegation support  
**Brief explanation:**   
**Expected results:**  
**Dependencies**
**Knowledge Prerequisite:**  
**Difficulty**
**Mentor:**  Félix Robles  
implies plugins support  
improve documentation and unit tests coverage  