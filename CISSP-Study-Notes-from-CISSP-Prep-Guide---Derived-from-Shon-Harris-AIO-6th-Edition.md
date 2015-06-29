CISSP Study Notes from CISSP Prep Guide

These notes were prepared from the The CISSP Prep Guide: Mastering the Ten Domains of Computer Security by Ronald L. Krutz, Russell Dean Vines, Edward M. Stroz and are not intended to be a replacement to the book.  

In addition to the CISSP Prep Guide I used the following resources to prepare for the exam:

n	The Information Security Management Handbook, Fourth Edition by Micki Krause and Harold F. Tipton 

n	The revised Michael Overly notes

n	The Boson Questions #2 and #3

n	Lots of misc. websites

n	And of course www.cccure.org

Good Luck!

JWG, CISSP


CISSP STUDY NOTES FROM CISSP PREP GUIDE	1
DOMAIN 1 – SECURITY MANAGEMENT PRACTICES	2
DOMAIN 2 – ACCESS CONTROL SYSTEMS	7
DOMAIN 3 – TELECOM AND NETWORK SECURITY	13
DOMAIN 4 – CRYPTOGRAPHY	34
DOMAIN 5 – SECURITY ARCHITECTURE AND MODELS	46
DOMAIN 6 – OPERATIONS SECURITY	56
DOMAIN 7 – APPLICATIONS AND SYSTEM DEVELOPMENT	63
DOMAIN 8 – BUSINESS CONTINUITY AND DISASTER RECOVERY PLANNING	70
DOMAIN 9 – LAW, INVESTIGATION AND ETHICS	78
DOMAIN 10 – PHYSICAL SECURITY	87

 

Domain 1 – Security Management Practices

The Big Three - C. I. A.
n	Availability Reliable and timely access to data and resources is provided to authorized individuals.
n	Integrity Accuracy and reliability of the information and systems are provided and any unauthorized modification is prevented.
n	Confidentiality Necessary level of secrecy is enforced and unauthorized disclosure is prevented.
n	Shoulder surfing Viewing information in an unauthorized manner by looking over the shoulder of someone else.
n	Social engineering Gaining unauthorized access by tricking someone into divulging sensitive information.

Security Definition
n	Vulnerability Weakness or a lack of a countermeasure. 
n	Threat agent Entity that can exploit a vulnerability. 
n	Threat: The danger of a threat agent exploiting a vulnerability. 
n	Risk: The probability of a threat agent exploiting a vulnerability and the associated impact. 
n	Control: Safeguard that is put in place to reduce a risk, also called a countermeasure.
n	Exposure: Presence of a vulnerability, which exposes the organization to a threat.

 

Control Types
n	Administrative controls are commonly referred to as “soft controls” because they are more management-oriented
n	Technical/Logical controls (also called logical controls) are software or hardware components, as in firewalls, IDS, encryption, identification and authentication mechanisms
n	Physical controls are items put into place to protect facility, personnel, and resources. Examples of physical controls are security guards, locks, fencing, and lighting

n	Defense-in-depth, which is the coordinated use of multiple security controls in a layered approach, as shown in Figure 2-2

 	

Categories of controls that can be used are administrative, technical, and physical

These categories can be combined with the below security controls to achieve a specific level of security control EG: Administrative deterrent, Administrative Preventive etc...


Deterrent Intended to discourage a potential attacker 
Preventive Intended to avoid an incident from occurring 
Corrective Fixes components or systems after an incident has occurred
Recovery Intended to bring the environment back to regular operations 
Detective Helps identify an incident’s activities and potentially an intruder 
Compensating Controls that provide an alternative measure of control

The control types described next (administrative, physical, and technical) are preventive in nature. These are important to understand when developing an enterprise wide security program

• Preventive: Administrative 
• Policies and procedures 
• Effective hiring practices 
• Pre-employment background checks 
• Controlled termination processes 
• Data classification and labeling
 • Security awareness
• Preventive: Physical 
• Badges, swipe cards 
• Guards, dogs 
• Fences, locks, mantraps 
• Preventive: Technical 
• Passwords, biometrics, smart cards 
• Encryption, secure protocols, call-back systems, database views, constrained user interfaces
 • Antimalware software, access control lists, firewalls, intrusion prevention system

ISO/IEC 27000 Series

BS7799 was considered to be a de facto standard, which means that no specific standards body was demanding that everyone follow the standard

British Standard 7799 (BS7799)

BS7799 Part 1, which outlined control objectives and a range of controls that can be used to meet those objectives

BS7799 Part 2, which outlined how a security program (ISMS) can be set up and maintained. BS7799


This standard laid out how security should cover a wide range of topics, some of which are listed here
n	Information security policy for the organization
n	Creation of information security infrastructure
n	Asset classification and control
n	Personnel security
n	Physical and environmental security
n	Communications and operations management
n	Access control
n	System development and maintenance
n	Business continuity management
n	Compliance

The industry has moved from the more ambiguous BS7799 standard to a whole list of ISO/IEC standards that attempt to compartmentalize and modularize the necessary components of an ISMS, as shown here:

n	ISO/IEC 27000 Overview and vocabulary 
n	ISO/IEC 27001 ISMS requirements 
n	ISO/IEC 27002 Code of practice for information security management
n	ISO/IEC 27003 Guideline for ISMS implementation 
n	 ISO/IEC 27004 Guideline for information security management measurement and metrics framework
n	ISO/IEC 27005 Guideline for information security risk management
n	 ISO/IEC 27006 Guidelines for bodies providing audit and certification of information security management systems
n	ISO/IEC 27011 Information security management guidelines for telecommunications organizations
n	ISO/IEC 27031 Guideline for information and communications technology readiness for business continuity 
n	ISO/IEC 27033-1 Guideline for network security 
n	ISO 27799 Guideline for information security management in health organizations

The following ISO/IEC standards are in development as of this writing: 
n	 ISO/IEC 27007 Guideline for information security management systems auditing 
n	 ISO/IEC 27013 Guideline on the integrated implementation of ISO/IEC 20000-1 and ISO/IEC 27001
n	ISO/IEC 27014 Guideline for information security governance 
n	 ISO/IEC 27015 Information security management guidelines for the finance and insurance sectors
n	ISO/IEC 27032 Guideline for cybersecurity 
n	 ISO/IEC 27033 Guideline for IT network security, a multipart standard based on ISO/IEC 18028:2006
n	ISO/IEC 27034 Guideline for application security 
n	 ISO/IEC 27035 Guideline for security incident management
n	 ISO/IEC 27036 Guideline for security of outsourcing 
n	 ISO/IEC 27037 Guideline for identification, collection, and/or acquisition and preservation of digital evidence

Note: PDCA cycle used in the ISO/IEC 27000 series (Used with permission from www.gammassl.co.uk)

 


Enterprise Architecture Development

n	Integrate all of our security efforts with our business efforts
n	First the stakeholders need to be identified, which is who will be looking at and using the architecture.
n	Next, the views need to be developed, which is how the information that is most important to the different stakeholders will be illustrated in the most useful manner
n	An enterprise architecture allows you to not only understand the company from several different views, but also understand how a change that takes place at one level will affect items at other levels
n	Security through obscurity Relying upon the secrecy or complexity of an item as its security, instead of practicing solid security practices

Various security Architecture Models and key terms

. 
• ISO/IEC 27000 series Industry-recognized best practices for the development and management of an information security management system. 


• Zachman framework Enterprise architecture framework used to define and understand a business environment developed by John Zachman.

The Zachman framework is a two-dimensional model that uses six basic communication interrogatives (What, How, Where, Who, When, and Why) intersecting with different viewpoints (Planner, Owner, Designer, Builder, Implementer, and Worker) to give a holistic understanding of the enterprise. This framework was developed in the 1980s and is based on the principles of classical business architecture that contain rules that govern an ordered set of relationships. The goal of this model is to be able to look at the same organization from different views (Planner, Owner, Designer, Builder, etc.). Different groups within a company need the same information, but presented in ways that directly relate to their responsibilities



• TOGAF Enterprise architecture framework used to define and understand a business environment developed by The Open Group.

Another enterprise architecture framework is The Open Group Architecture Framework (TOGAF), which has its origins in the U.S. Department of Defense. It provides an approach to design, implement, and govern an enterprise information architecture. TOGAF is a framework that can be used to develop the following architecture types
• Business Architecture 
• Data Architecture 
• Applications Architecture 
• Technology Architecture
So this architecture framework can be used to create individual architectures through the use of its Architecture Development Method (ADM). This method is an iterative and cyclic process that allows requirements to be continuously reviewed and the individual architectures updated as needed.


 • SABSA framework Risk-driven enterprise security architecture that maps to business initiatives, similar to the Zachman framework.
 • DoDAF U.S. Department of Defense architecture framework that ensures interoperability of systems to meet military mission goals.
 • MODAF Architecture framework used mainly in military support missions developed by the British Ministry of Defence. 


• CobiT Set of control objectives used as a framework for IT governance developed by Information Systems Audit and Control Association (ISACA) and the IT Governance Institute (ITGI).

. CobiT is broken down into four domains: Plan and Organize, Acquire and Implement, Deliver and Support, and Monitor and Evaluate.

Each category drills down into subcategories. For example, the Acquire and Implement category contains the following subcategories: • Acquire and Maintain Application Software • Acquire and Maintain Technology Infrastructure • Develop and Maintain Procedures • Install and Accredit Systems • Manage Changes So this CobiT domain

IS Auditors use CobiT provides a “checklist” approach to IT governance



 • SP 800-53 Set of controls that are used to secure U.S. federal systems developed by NIST.

Government auditors use SP 800-53 as their “checklist” approach for ensuring that government agencies are compliant with government-oriented regulations

 
 

 • COSO Internal control model used for corporate governance to help prevent fraud developed by the Committee of Sponsoring Organizations (COSO) of the Treadway Commission. 

CobiT was derived from the COSO framework, developed by the Committee of Sponsoring Organizations (COSO) of the Treadway Commission in 1985 to deal with fraudulent financial activities and reporting. The COSO framework is made up of the following components: • Control environment • Management’s philosophy and operating style • Company culture as it pertains to ethics and fraud • Risk assessment • Establishment of risk objectives • Ability to manage internal and external change • Control activities • Policies, procedures, and practices put in place to mitigate risk • Information and communication • Structure that ensures that the right people get the right information at the right time • Monitoring • Detecting and responding to control deficiencies COSO is a model for corporate governance, and CobiT is a model for IT governance. COSO deals more at the strategic level, while CobiT focuses more at the operational level


• ITIL Best practices for information technology services management processes developed by the United Kingdom’s Office of Government Commerce.


The Information Technology Infrastructure Library (ITIL) is the de facto standard of best practices for IT service management. ITIL was created because of the increased dependence on information technology to meet business needs

ITIL is a customizable framework

. It provides the goals, the general activities necessary to achieve these goals, and the input and output values for each process required to meet these determined goals. Although ITIL has a component that deals with security, its focus is more toward internal service level agreements between the IT department and the “customers” it serves


 • Six Sigma Business management strategy developed by Motorola with the goal of improving business processes. 

Six Sigma is a process improvement methodology. It is the “new and improved” Total Quality Management (TQM) that hit the business sector in the 1980s. Its goal is to improve process quality by using statistical methods of measuring operation effi-ciency and reducing variation, defects, and waste. Six Sigma is being used in the security assurance industry in some instances to measure the success factors of different controls and procedures. Six Sigma was developed by Motorola with the goal of identifying and removing defects in its manufacturing processes.


Capability Maturity Model Integration (CMMI) P

1.	Plan and organize 2. Implement 3. Operate and maintain 4. Monitor and evaluate





Other Important Concepts
n	Identification – Means in which user claims Identity
n	Authentication – Establishes the users Identity
n	Accountability – Systems ability to determine actions of users
n	Authorization – rights and permissions granted to an individual
n	Privacy – Level of confidentiality that a user is given

Objective of Security is to reduce effects of threats and vulnerabilities to a tolerable level.

Risk Analysis
Assess the following:
n	Impact of the threat
n	Risk of the threat occurring (likelihood)

Controls reduce both the impact of the threat and the likelihood of the threat, important in cost benefit of controls.

Data Classification
n	Data classification has high level enterprise wide benefit
n	Demonstrates organizations commitment to security
n	Helps identify sensitive and vital information
n	Supports C.I.A.
n	May be required for legal regulatory reasons

Data owners are responsible for defining the sensitivity level of the data.

Government Classification Terms:
n	Unclassified – Neither sensitive nor classified, public release is acceptable
n	Sensitive But Unclassified (SBU) – Minor secret, no serious damage if disclosed
n	Confidential – disclosure could cause damage to National Security
n	Secret - disclosure could cause serious damage to National Security
n	Top Secret – Highest Level - disclosure could cause exponentially grave damage to National Security

In addition must have a Need to Know – just because you have “secret” clearance does not mean all “secret” data just data with a need to know.

Additional Public Classification Terms
n	Public – similar to unclassified, should not be disclosed but is not a problem if it is
n	Sensitive – data protected from loss of Confidentiality and integrity
n	Private – data that is personal in nature and for company use only
n	Confidential – very sensitive for internal use only - could seriously negatively impact the company

Classification Criteria
n	Value - number one criteria, if it is valuable it should be protected
n	Age – value of data lowers over time, automatic de-classification
n	Useful Life – If the information is made obsolete it can often be de-classified
n	Personal Association – If the data contains personal information it should remain classified

Distribution may be required in the event of the following:
n	Court Order – may be required by court order
n	Government Contracts – government contractors may need to disclose classified information
n	Senior Level Approval – senior executives may approve release

Information Classification Roles
Owner
n	May be executive or manager
n	Owner has final corporate responsibility of the data protection
n	Makes determination of classification level
n	Reviews classification level regularly for appropriateness
n	Delegates responsibility of data protection to the Custodian

Custodian
n	Generally IT systems personnel
n	Running regular backups and testing recovery
n	Performs restoration when required
n	Maintains records in accordance with the classification policy

User
n	Anyone the routinely uses the data
n	Must follow operating procedures
n	Must take due care to protect
n	Must use computing resources of the company for company purposes only

Policies Standards, Guidelines and Procedures
n	Policies are the highest level of documentation
n	Standards, Guidelines and Procedures derived from policies
n	Should be created first, but are no more important than the rest

Senior Management Statement – general high-level statement
n	Acknowledgment of importance of computing resources
n	Statement of Support for information security
n	Commitment to authorize lower level Standards, Guidelines and Procedures

Regulatory Policies – company is required to implement due to legal or regulatory requirements
n	Usually very detailed and specific to the industry of the organization
n	Two main purposes
n	To ensure the company is following industry standard procedures
n	To give the company confidence they are following industry standard procedures

Advisory Polices – not mandated but strongly suggested.  
n	Company wants employees to consider these mandatory.
n	Advisory Policies can have exclusions for certain employees or job functions

Informative Policies
n	Exist simply to inform the reader
n	No implied or specified requirements

Standards, Guidelines and Procedures
n	Contain actual detail of the policy
n	How the policies should be implemented
n	Should be kept separate from one another
n	Different Audiences
n	Security Controls are different for each policy type
n	Updating the policy is more manageable

Standards - Specify use of technology in a uniform way, compulsory

Guidelines – similar to standards but not compulsory, more flexible

Procedures – Detailed steps, required, sometimes called “practices”, lowest level

Baselines – baselines are similar to standards, standards can be developed after the baseline is established

Roles and Responsibilities
n	Senior Management – Has ultimate responsibility for security
n	Infosec Officer – Has the functional responsibility for security
n	Owner – Determines the data classification
n	Custodian - Preserves C.I.A.
n	User – Performs in accordance with stated policy
n	Auditor – Examines Security

Risk Management
Mitigate (reduce) risk to a level acceptable to the organization.

Identification of Risk
n	Actual threat
n	Possible consequences
n	Probable frequency
n	Likely hood of event

Risk Analysis
n	Identification of risks
n	Benefit - cost justification of counter measures

Risk Analysis Terms
n	Asset – Resource, product, data
n	Threat – Action with a negative impact
n	Vulnerability – Absence of control
n	Safeguard – Control or countermeasure

n	Exposure Factor
% of asset loss caused by threat

n	Single Loss Expectancy (SLE) – Expected financial loss for single event
SLE = Asset Value x Exposure Factor

n	Annualized Rate of Occurrence (ARO) – represents estimated frequency in which threat will occur within one year

n	Annualized Loss Expectancy (ALE) – Annually expected financial loss
ALE = SLE x ARO

Risk Analysis
n	Risk analysis is more comprehensive than a Business Impact Analysis
n	Quantitative – assigns objective numerical values (dollars)
n	Qualitative – more intangible values (data)
n	Quantitative is a major project that requires a detailed process plan



Preliminary Security Examination (PSE)
n	Often conducted prior to the quantitative analysis.  
n	PSE helps gather elements that will be needed for actual RA

Risk Analysis Steps
1)	Estimate of potential loss
2)	Analyze potential threats
3)	Define the Annualized Loss Expectancy (ALE)

Categories of Threats
n	Data Classification – malicious code or logic
n	Information Warfare – technically oriented terrorism
n	Personnel – Unauthorized system access
n	Application / Operational – ineffective security results in data entry errors
n	Criminal – Physical destruction, or vandalism
n	Environmental – utility outage, natural disaster
n	Computer Infrastructure – Hardware failure, program errors
n	Delayed Processing – reduced productivity, delayed collections processing

Annualized Loss Expectancy (ALE)
n	Risk analysis should contain the following:
n	Valuation of Critical Assets
n	Detailed listing of significant threats
n	Each threats likelihood
n	Loss potential by threat
n	Recommended remedial safeguards

Remedies
n	Risk Reduction - implementation of controls to alter risk position
n	Risk Transference – get insurance, transfer cost of a loss to insurance
n	Risk Acceptance – Accept the risk, absorb loss

Qualitative Scenario Procedure
n	Scenario Oriented
n	List the threat and the frequency
n	Create exposure rating scale for each scenario
n	Scenario written that address each major threat
n	Scenario reviewed by business users for reality check
n	Risk Analysis team evaluates and recommends safeguards
n	Work through each finalized scenario
n	Submit findings to management

Value Assessment
n	Asset valuation necessary to perform cost/benefit analysis
n	Necessary for insurance
n	Supports safeguard choices

Safeguard Selection
n	Perform cost/benefit analysis
n	Costs of safeguards need to be considered including
n	Purchase, development and licensing costs
n	Installation costs
n	Disruption to production
n	Normal operating costs

Cost Benefit Analysis
ALE (PreControl) – ALE (PostControl) = Annualized value of the control

Level of manual operations
n	The amount of manual intervention required to operate the safeguard
n	Should not be too difficult to operate

Auditability and Accountability
Safeguard must allow for auditability and accountability

Recovery Ability
n	During and after the reset condition
n	No asset destruction during activation or reset
n	No covert channel access to or through the control during reset
n	No security loss after activation or reset
n	Defaults to a state that does not allow access until control are fully operational

Security Awareness Training
Benefits of Awareness
n	Measurable reduction in unauthorized access attempts
n	Increase effectiveness of control
n	Help to avoid fraud and abuse

Periodic awareness sessions for new employees and refresh other

Methods of awareness improvement
n	Live interactive presentations
n	CBTs
n	Publishing of posters and newsletters
n	Incentives and awards
n	Reminders, login banners

Training & Education
n	Security training for Operators
n	Technical training
n	Infosec training
n	Manager training


 
Domain 2 – Access Control Systems

C - Confidentiality
I - Integrity
A - Availability

Confidentiality
n	Not disclosed to unauthorized person

Integrity
n	Prevention of modification by unauthorized users
n	Prevention of unauthorized changes by otherwise authorized users
n	Internal and External Consistency
n	Internal Consistency within the system (i.e. within a database the sum of subtotals is equal to the sum of all units)
n	 External Consistency – database with the real world (i.e. database total is equal to the actual inventory in the warehouse)

Availability
n	Timely access

Three things to consider
n	Threats – potential to cause harm
n	Vulnerabilities – weakness that can be exploited
n	Risk – potential for harm

Controls
n	Preventative – prevent harmful occurrence
n	Detective – detect after harmful occurrence
n	Corrective – restore after harmful occurrence

Controls can be:
n	Administrative – polices and procedures
n	Logical or Technical  - restricted access
n	Physical – locked doors

Three types of access rules:
1.	Mandatory access control (MAC): Authorization of subject’s access to an object depends on labels (sensitivity levels), which indicate subject’s clearance, and the classification or sensitivity of the object
	Every Object is assigned a sensitivity level/label and only users authorized up to that particular level can access the object
	Access depends on rules and not by the identity of the subjects or objects alone
	Only administrator (not owners) may change category of a resource — Orange book B-level
	Output is labeled as to sensitivity level
	Unlike permission bits or ACLs, labels cannot ordinarily be changed
	Can’t copy a labeled file into another file with a different label
	Rule based AC

2.	Discretionary Access Control (DAC):  Subject has authority, within certain limits, to specify what objects can be accessible (e.g., use of ACL)
	User-directed means a user has discretion
	Identity-based means discretionary access control is based on the subjects identity
	Very common in commercial context because of flexibility
	Orange book C level
	Relies on object owner to control access
	Identity Based AC
3.	Non-Discretionary Access Control: Central authority determines what subjects can have access to certain objects based on organization’s security policy (good for high turnover)
	May be based on individual’s role in the organization (Role-Based) or the subject’s responsibilities or duties (task-based)

Lattice based – provides least access privileges of the access pair
n	Greatest lower bound
n	Lowest upper bound

	Preventative	Detective
Administrative	Policies and procedures, pre-employment background checks, strict hiring practices, employment agreements, friendly and unfriendly employee termination procedures, vacation scheduling, labeling of sensitive materials, increased supervision, security awareness training, behavior awareness, and sign-up procedures to obtain access to information systems and networks.	Polices and procedures, job rotation, sharing of responsibilities
Technical	Logical system controls, smart cards, bio-metrics, menu shell	IDS, logging, monitoring, clipping levels
Physical	Restrict physical access, guards, man trap, gates	Motion detectors, cameras, thermal detectors
	
Identification and Authentication
Identification establishes accountability


Three Factor Authentication
n	Something you know (password)
n	Something you have (token)
n	Something you are (biometrics)
Sometimes - something you do

Passwords
n	Static – same each time
n	Dynamic – changes each time you logon

Tokens – Smartcards
Static Password (like software with pin)
n	Owner Authenticates to the token
n	Token authenticates to the system

Synchronous Dynamic Password
n	Token – generates passcode value
n	Pin – user knows
n	Token and Pin entered into PC
n	Must fit in valid time window

Asynchronous
n	Similar to synchronous, new password is generated asynchronously, No time window

Challenge Response
n	System generates challenge string
n	User enters into token
n	Token generates response entered into workstation
n	Mechanism in the workstation determines authentication

Biometrics – something you are
n	Identify – one to many
n	Authenticate – one to one

False Rejection Rate (FRR) – Type I error

False Acceptance Rate (FAR) – Type II error

Crossover Error Rate – (CER) – CER = % when FRR = FAR

Biometric Issues
n	Enrollment Time – Acceptable rate is 2 minutes per person
n	Throughput Time – acceptable rate is 10 people per minute

Acceptability Issues – privacy, physical, psychological

Types of Biometrics
n	Fingerprints: Are made up of ridge endings and bifurcations exhibited by the friction ridges and other detailed characteristics that are called minutiae.
n	Retina Scans: Scans the blood-vessel pattern of the retina on the backside of the eyeball.
n	Iris Scans: Scan the colored portion of the eye that surrounds the pupil.
n	Facial Scans: Takes attributes and characteristics like bone structures, nose ridges, eye widths, forehead sizes and chin shapes into account.
n	Palm Scans: The palm has creases, ridges and grooves throughout it that are unique to a specific person.
n	Hand Geometry: The shape of a person’s hand (the length and width of the hand and fingers) measures hand geometry.
n	Voice Print: Distinguishing differences in people’s speech sounds and patterns.
n	Signature Dynamics: Electrical signals of speed and time that can be captured when a person writes a signature.
n	Keyboard Dynamics: Captures the electrical signals when a person types a certain phrase.
n	Hand Topology: Looks at the size and width of an individual’s hand and fingers.

Single Sign On
Kerberos
n	Symmetric key encryption
n	KDC – Kerberos-trusted Key Distribution Center
n	TGS – Ticket Granting Service
n	AS – Authentication Server

Kerberos
1.	KDC knows secret keys of Client and Server
2.	KDC exchanges info with the Client and the Server using symmetric keys
3.	Using TGS grants temporary symmetric key
4.	Client and Server communicate using the temporary session key

Initial Exchange
Client sends Hash Password to the TGS Server, TGS verifies with the Auth. Server
TGS Server responds with:
1) Key for Client and TGS server encrypted with Client Key [K(c,tgs)]Kc
2) Ticket Granting Ticket (TGT) = [K(c, tgs), c,a,v]K(tgs)

Request for Service
Client sends request for service to TGS with
1) TGT = [K(c, tgs), c,a,v]K(tgs)
2) Authenticator K(c, tgs)

TGS Issues Ticket for Service
TGS sends Client back ticket for server and authenticator for server
1) Ticket T(c,s) = [s,c,a,v,K(c,s)]Ks
2) [K(c,s)]K(c,tgs)

Receive Service from Server
Client sends Server
1) Ticket T(c,s) = [s,c,a,v,K(c,s)]Ks
2) authenticator = [c,t,key]K(c,s)

Kerberos weaknesses
n	Replay is possible within time frame
n	TGS and Auth server are vulnerable as they know everything
n	Initial exchange passed on password authentication
n	Keys are vulnerable

SESAME – Secure European System for Applications in a Multi-vendor Environment
n	Uses Needham-Schroeder protocol
n	Uses public key cryptography
n	Supports MD5 and CRC32 Hashing
n	Uses two tickets
1)	One contains authentication
2)	One contains the access rights to the client

SESAME weaknesses
n	Only authenticates by using first block of message
n	Initial exchange passed on password authentication
n	SESAME incorporates two certificates or tickets:  One certificate provides authentication as in Kerberos and the other certificate defines the access privileges that are assigned to a client.

KryptoKnight
n	Peer to peer relationship between KDC – Key Distribution Center and parties (Client and Server)
n	NetSP is based on KryptoKnight
n	Supported by RACF
n	Authentication 
n	Key Distribution 
n	Data Privacy 
n	Data Integrity 
n	Single Sign-On 
n	Administration 

Access Control - Centralized and Decentralized
Centralized
n	RADIUS - Remote Access Dial-In User Service (incorporates an AS and dynamic password)
n	TACACS – Terminal Access Controller Access Control System (for network applications, static pwd)
n	TACACS+ – Terminal Access Controller Access Control System Plus, supports token authentication

CHAP – Challenge Handshake Authentication Protocol
n	Supports encryption, protects password

Decentralized
Relational Database Security
n	Relational Databases support queries
n	Object oriented databases do not support queries

Relational Database
n	Data structures called tables (relations)
n	Integrity Rules on allowable values
n	Operators on the data in tables

Persistency – preservation of integrity through the use of nonvolatile storage media

Schema
n	Description of the database
n	Defined by Data Description Layer (DDL)

Database Management System (DBMS)
n	provides access to the database
n	Allows restriction of access

Relational Database
n	Relation (table) is the basis of a relational database – relation is represented by a table
n	Rows = Records (tuples)
n	Column = Attributes

	Attribute-1	Attribute-2	Attribute-3
Record-1			
Record-2			

Primary Key
n	Unambiguously identifies a record.  Points to a record (tuple)
n	Every row (record, tuple) must  contain the primary key of the relation (table)

Cardinality - # of rows in a relationship (table)

Degree - # of columns in a relationship (table)

Candidate key  - any identifier that is a unique to the record

Foreign Key – any value that matches the primary key of another relation (table)

Relational Database – best suited for text

Relational Database Operations
n	Select – based on criteria i.e. all items with value > $300.00
n	Join - join tables based on a common value
n	Union – forms a new relation (table) from two other relations
n	View – (virtual table) uses join, project, select - Views can be used to restrict access (least privileges)
n	Query plan
n	Comprised of implementation procedures, lowest cost plan based on “cost”
n	Costs are CPU time, Disk Access
n	Bind – used to create plan

Data Normalization
Ensures that attributes in a table rely only on the primary key
n	Eliminates repeating groups
n	Eliminates redundant data
n	Eliminates attributes not dependent on the primary key

SQL – Structured Query Language
n	Select
n	Update
n	Delete
n	Insert
n	Grant – Access Privileges
n	Revoke – Access Privileges

Object Oriented Databases - OODB
n	Best suited for multi-media, graphics
n	Steep learning curve
n	High overhead


Intrusion Detection
Network Based
n	Real Time
n	Passive

Host Based 
n	System and event logs
n	Limited by log capabilities


Signature Based – (Knowledge Based)
n	Signatures of an attack are stored and referenced
n	Failure to recognize slow attacks
n	Must have signature stored to identify

Statistical Anomaly Based (Behavior Based)
n	IDS determines “normal” usage profile using statistical samples
n	Detects anomaly from the normal profile

Access Control Issues
n	Confidentiality
n	Integrity
n	Availability
n	Accountability of users

Measures for compensating for both internal and external access violations
n	Backups
n	RAID – Redundant Array of Inexpensive Disks
n	Fault Tolerance
n	Business Continuity Planning
n	Insurance
 
Domain 3 – Telecom and Network Security

Management Concepts
Technology Concepts

n	Confidentiality – no disclosure of data
n	Integrity – no alteration of data
n	Availability – no destruction of data

Remote Access Security Management

Remote Connections
n	xDSL – Digital Subscriber Line
n	Cable modem
n	Wireless (PDAs)
n	ISDN – Integrated Services Digital Network

Securing External Remote Connections
n	VPN – Virtual Private Network
n	SSL – Secure Socket Layer
n	SSH – Secure Shell

Remote Access Authentication
n	RADIUS – Remote Access Dial-In User Server
n	TACACS – Terminal Access Controller Access Control Server

Remote Node Authentication
n	PAP – Password Authentication Protocol – clear text
n	CHAP – Challenge Handshake Authentication Protocol – protects password

Remote User Management
n	Justification of remote access
n	Support Issues
n	Hardware and software distribution

Intrusion Detection
n	Notification
n	Remediation

Creation of:
n	Host and networked based monitoring
n	Event Notification
n	CIRT – Computer Incident Response Team
n	CIRT Performs
n	Analysis of event
n	Response to incident
n	Escalation path procedures
n	Resolution – post implementation follow up

Intrusion Detection Systems
n	Network Based – Commonly reside on a discrete network segment and monitor the traffic on that network segment.
n	Host Based – Use small programs, which reside on a host computer.  Detect inappropriate activity only on the host computer, not the network segment.
n	Knowledge Based – Signature based
n	Behavioral Based – Statistical Anomaly

Knowledge Based
Pros	Cons
Low false alarms	Resource Intensive
Alarms Standardized	New or unique attacks not found

Behavior Based – less common
Pros	Cons
Dynamically adapts	High False Alarm rates
Not as operating system specific	User activity may not be static enough to implement

CIRT – (CERT) – Computer Incident Response Team
Responsibilities:
n	Manage the company’s response to events that pose a risk
n	Coordinating information
n	Mitigating risk, minimize interruptions
n	Assembling technical response teams
n	Management of logs
n	Management of resolution

Network Availability
n	RAID – Redundant Array of Inexpensive Disks
n	Back Up Concepts
n	Manage single points of failure

RAID – Redundant Array of Inexpensive Disks
n	Fault tolerance against server crashes
n	Secondary – improve system performance
n	Striping – Caching and distributing on multiple disks
n	RAID employs the technique of striping, which involves partitioning each drive's storage space into units ranging from a sector (512 bytes) up to several megabytes. The stripes of all the disks are interleaved and addressed in order.
n	Hardware and software implementation

RAID Advisory Board
n	Three types – Failure Resistant Disk Systems (FRDS) - the only current standard, Failure Tolerant Disk Systems, and Disaster Tolerant Disk Systems.
n	FRDS: provides the ability to reconstruct the contents of a failed disk onto a replacement disk.  
n	Enables the continuous monitoring of these parts and the alerting of their failure
n	FRDS+ 
n	Protect from disk failure – can reconstruct disks by automatically hot swapping while server is running
n	Includes environmental
n	FRDS+ adds hazard warnings

RAID Levels
RAID 0 (STRIPPING)
n	Creates one large disk by using multiple disks – striping
n	No redundancy
n	No fault tolerance (1 fail = all fail)
n	Read/Write performance is increased

RAID 1 (MIRRORING)
n	Mirroring
n	Duplicates data on other disks (usually one to one ratio)
n	Expensive (doubles cost of storage)

RAID 2 (HAMMING CODE PARITY)
n	Multiple disks
n	Parity information created using a hamming code
n	Can be used in 39 disk array 32 Data and 7 recovery
n	Not used, replaced by more flexible levels

RAID 3 (BYTE LEVEL PARITY) RAID 4 (BLOCK LEVEL PARITY)
n	RAID 3 – Byte level
n	RAID 4 – Block level
n	Stripe across multiple drives
n	Parity information on a parity drive
n	Provides redundancy
n	Can affect performance with single parity drive

RAID 5 (INTERLEAVE PARITY)
n	Most popular
n	Stripes data and parity information across all drives
n	Uses interleave parity
n	Reads and writes performed concurrently
n	Usually 3-5 drives.  If one drive fails, can reconstruct the failed drive by using the information from the other 2.

RAID 7 (SINGLE VIRTUAL DISK)
n	Functions as a single virtual disk
n	Usually software over Level 5 hardware
n	Enables the drive array to continue to operate if any disk or any path to any disk fails.

RAID Summary
0 – Striping
1 – Mirroring
2 – Hamming code parity
3 – Byte level parity
4 – Block level parity
5 – Interleave parity
7 – Single Virtual Disk

Other Types of Fault Tolerance
Redundant Servers
n	Primary Server mirrors to secondary server
n	Fail-over or rollover to secondary in the event of a failure
n	Server fault tolerance can be warm or hot

Server Cluster
n	Group of independent servers managed as a single system
n	Load Balancing
n	Improves performance
n	“Server Farm”
n	Microsoft Cluster Server

 

Backup Methodologies

Full Back Up – every file

Incremental
n	Only files that have been changed or added recently
n	Only files with their archive bit set are backed up. 
n	This method is fast and uses less tape space but has some inherent vulnerabilities, one being that all incremental backups need to be available and restored from the date of the last full backup to the desired date should a restore be needed.
n	Restore = last full backup plus each incremental

Differential
n	Only files that have changed since the last backup
n	All files to the full backup (additive)
n	Restore = full backup plus the last differential

Types of Tape
n	DAT – Digital Audio Tape
n	QIC – Quarter Inch Cartridge – Small and slow
n	8mm Tape – Superceded by DLT
n	DLT – Digital Linear Tape – 4mm tape – large and fast

Other media
CD – permanent backups, longer shelf life than tape
ZIP – JAZZ – Common
Tape Array – 32 to 63 Tape Array using RAID technology
HSM – Hierarchical.  Provides a continuous on-line backup by using optical or tape ‘jukeboxes’, similar to WORMs.

Common Backup Problems
n	Slow transfer of data to backup
n	Retrieval time to restore
n	Off hour processing and monitoring
n	Server disk space expands over time
n	Loss of data between last back up
n	Physical security of tapes

Single Points of Failure
Cabling Failures– 
n	Coaxial: many workstations or servers attached to the same segment of cable, which creates a single point of failure if it is broken (similar to cable TV cabling).  Exceeding cable length is a source of failure.
n	Twisted Pair: (CAT3 and CAT 5) The difference between the two has to do with the tightness the copper wires are wound. Tightness determines its resistance to interference.  CAT3 is older.  Cable length is a common failure
n	Fiber Optic: Immune to EMI.  Longer usable length (upto 2kms).  Drawback is costs.

Technology Failures
Ethernet
n	Most Popular
n	Extremely resistance to failure, especially in a star-wired config.

Token Ring 
n	Since token is passed by every station on the ring
n	NIC set at wrong speed or in error state can bring the network down

FDDI – Fiber Distributed Data Interface
n	Dual rings fault tolerance (if first ring fails, the secondary ring begins working)
n	Sometimes uses second ring for improved performance

Leased Lines
T1 and ISDN – go with multiple vendors to reduce failures

Frame Relay
n	Public switched WAN
n	Highly Fault Tolerant
n	Bad segment diverts packets
n	Can use multiple vendors for high availability

Other Single Points of Failure
n	Can be any device where all traffic goes through a single device - Router, firewall, hub, switch
n	Power failure – surges, spikes – install UPS

Note: Trivial File Transfer Protocol (TFTP) is good tool for router configuration

Classes of Network Abuse
Class A – unauthorized access through circumvention of security access controls. Masquerading, logon abuse (primarily internal attacks)
Class B – non-business use of systems
Class C – Eavesdropping
n	Active: Tampering with a transmission to create a covert signaling channel or probing the network
n	Passive: Covertly monitoring or listening to transmissions that is unauthorized.
n	Covert Channel: using a hidden unauthorized communication
n	Tapping: refers to the physical interception of a transmission medium (like splicing of cable).
Class D – Denial of Service Saturation of network services
Class E – Network Intrusion – penetration (externally)
n	Spoofing – A spoofing attack involves nothing more than forging one's source address. It is the act of using one machine to impersonate another.
n	Piggy Backing – attack using another users connection
n	Back Door – attack via dial up or external connection
Class F – Probing
n	Gives an intruder a road map of the network for DoS attack
n	Gives a list of available services
n	Traffic analysis via ‘sniffers’ which scans the host for available services
n	Like a telephone wiretap allows the FBI to listen in on other people's conversations, a "sniffing" program lets someone listen in on computer conversations.
n	Tools: Telnet (manual), vulnerability scanners (automatic).

Common DoS Attacks
n	Filling hard drive space with email attachments
n	Sending a message that resets a targets host subnet mask causing routing disruption
n	Using up all of the target’s resources to accept network connections

Additional DoS Attacks:
Buffer Overflow Attack
n	When a process receives much more data than expected.
n	Since buffers are created to contain a finite amount of data, the extra information - which has to go somewhere - can overflow into adjacent buffers, corrupting or overwriting the valid data held in them.
n	PING – Packet Internet Groper – uses ICMP – Internet Control Message Protocol
n	PING of Death- Intruder sends a PING that consists of an illegally modified and very large IP datagram, thus overfilling the system buffers and causing the system to reboot or hang.
SYN Attack
n	Attacks the buffer space during a Transmission Control Protocol (TCP)
n	Attacker floods the target system’s ‘in-process’ queue with connection requests causing the system to time-out.
Teardrop Attack
n	 Modifying the length of the fragmentation fields in the IP Packet
n	When a machine receives this attack, it is unable to handle the data and can exhibit behavior ranging from a lost Internet connection to the infamous blue screen of death. Becomes confuse and crashes.
Smurf Attack
n	(Source Site) Sends spoofed network request to large network (bounce site) all machines respond to the (target site).  IP broadcast addressing.
Fraggle Attack
n	The "smurf" attack's cousin is called "fraggle", which uses UDP echo packets in the same fashion as the ICMP echo packet.

Common Session Hijacking Attacks
n	IP Spoofing – IP spoofing is used to convince a system that it is communicating with a known entity that gives an intruder access. IP spoofing involves altering the packet at the TCP level. The attacker sends a packet with an IP source address of a known, trusted source.  E-mail spoofing is the forgery of an e-mail header so that the message appears to have originated from someone or somewhere other than the actual source.
n	TCP Sequence number – tricks the target in believing that it’s connected to a trusted host and then hijacks the session by predicting the target’s choice of an initial TCP Sequence number.  Then it’s used to launch various other attacks on other hosts.

Salami Attack:  A series of minor computer crimes that are part of a larger crime. 

Rainbow Series
n	Redbook – TNI - Trusted Network Interpretation
n	Time and technological changes lessen the relevancy of the TNI to contemporary networking.
n	Deals with technical issues outside the scope of the Orange Book wrt to networks
n	Redbook interprets the Orange Book
n	Orange Book – Trusted Computer Security Evaluation Criteria

TNI Evaluation Classes
D – Minimal protection
C – Discretionary protection
C1 – Discretionary Security Protection
C2 – Controlled Access protection
B – Mandatory
B1 – Labeled Security
B2 – Structured
B3- Security Domains

Technology Concepts
Protocols: is a standard set of rules that determines how computers communicate with each other across networks despite their differences (PC, UNIC, Mac..)
Layered architecture: shows how communication should take place
n	Clarify the general functions of a communication process
n	To break down complex networking processes into more manageable sublayers
n	Using industry-standard interfaces enables interoperability
n	To change the features of one layer without changing all of the code in every layer
n	Easier troubleshooting
 

OSI – Open Systems Interconnect Model
Layer 7	Application	Security: Confidentiality, authentication, data integrity, non-repudiation
Technology: gateways
Protocols: FTP, SMB, TELNET, TFTP, SMTP, HTTP, NNTP, CDP, GOPHER, SNMP, NDS, AFP, SAP, NCP, SET	n	Responsible for all application-to-application communications. User information maintained at this layer is user data.
Layer 6	Presentation	Security: confidentiality, authentication, encryption
Technology: gateway
Protocols: ASCII, EBCDIC, POSTSCRIPT, JPEG, MPEG, GIF	n	Responsible for the formatting of the data so that it is suitable for presentation. Responsible for character conversion (ASCII/EBCDIC), Encryption/Decryption, Compression, and Virtual Terminal Emulation. User information maintained at this layer is called messages.
Layer 5	Session	Security: None
Technology: gateways
Protocols: Remote Procedure Calls (RPC) and SQL, RADIUS, DNS, ASP	n	Responsible for the setup of the links, maintaining of the link, and the link tear-down between applications.

Layer 4	Transport	Security: Confidentiality, authentication, integrity
Technology: gateways
Protocols: TCP, UDP, SSL, SSH-2, SPX, NetBios, ATP	n	Responsible for the guaranteed delivery of user information. It is also responsible for error detection, correction, and flow control.  User information at this layer is called datagrams.
Layer 3	Network	Security: confidentiality, authentication, data integrity
Technology: virtual circuits (ATM), routers
Protocols: IP, IPX, ICMP, OSPF, IGRP, EIGRP, RIP, BOOTP, DHCP, ISIS, ZIP, DDP, X.25	n	Responsible for the routing of user data from one node to another through the network including the path selection. Logical addresses are used at this layer. User information maintained at this layer is called packets.
Layer 2	Data Link	Security: confidentiality, 
Technology: bridges, switch
Protocols: L2F, PPTP, L2TP, PPP, SLIP, ARP, RARP, SLARP, IARP, SNAP, BAP, CHAP, LCP, LZS, MLP, Frame Relay, Annex A, Annex D, HDLC, BPDU, LAPD, ISL, MAC, Ethernet, Token Ring, FDDI	n	Responsible for the physical addressing of the network via MAC addresses. Ther are two sublevels to the Data-Link layer. MAC and LLC. The Data-Link layer has error detection, frame ordering, and flow control. User information maintained at this layer is called frames. 
Layer 1	Physical	Security: confidentiality
Technology: ISDN, Hubs, Repeaters, Cables
Protocols: 10BaseT, 100BaseT, 1000BaseT, 10Base2, 10Base5, OC-3, OC-12,  DS1, DS3, E1, E3, ATM, BRI, PRI, X.23	n	Responsible for the physical transmission of the binary digits through the physical medium. This layer includes things such as the physical cables, interfaces, and data rate specifications. User information maintained at this layer is called bits (the 1s and 0s).

Data encapsulation is the process in which information from one packet is wrapped around or attached to the data of another packet.  In OSI model each layer encapsulates the layer immediately above it.
 

OSI Layers
n	Process down the stack and up the stack
n	Each layer communicates with corresponding layer through the stack.

OSI Security - 6 Security Services.  A security service is a collection of security mechanisms, files, and procedures that help protect the network.
n	Authentication
n	Access control
n	Data confidentiality
n	Data integrity
n	Non-repudiation
n	Logging and monitoring

OSI Security - 8 Security Mechanisms.  A security mechanism is a control that is implemented in order to provide the 6 basic security services.
n	Encipherment
n	Digital signature
n	Access Control
n	Data Integrity
n	Authentication
n	Traffic Padding
n	Routing Control
n	Notarization

TCP/IP – Suite of Protocols

OSI	TCP/IP	Protocols	Description
Application	Application Layer
		Consists of the applications and processes that use the network.
Presentation			
Session			
Transport	Host to Host	TCP and UDP	Provides end-to-end data delivery service to the Application Layer.
Network	Internet Layer	IP, ARP, RARP, ICMP	Defines the IP datagram and handles the routing of data across networks.

Data link	Network Access		Consists of routines for accessing physical networks and the electrical connection.

Physical			

Host-to-Host Transport Layer Protocols:
TCP – Transmission Control Protocol
n	Connection Oriented
n	Sequenced Packets
n	Acknowledgment is sent back for received packets
n	If no acknowledgement then packet is resent
n	Packets are re-sequenced
n	Manageable data flow is maintained

NOTE: TCP and UDP use port numbers greater than 1023

UDP
n	Best effort
n	Doesn’t care about sequence order
n	Connectionless
n	Less overhead and faster than TCP

Internet Layer Protocols
IP – Internet Protocol
n	All hosts on a network have an IP address
n	Each data packet is assigned the IP address of the sender and receiver
n	It provides an ‘unreliable datagram service’.  Provides:
n	No guarantees that the packet will be delivered
n	No guarantee that the packet will be delivered only once
n	No guarantee that it will be delivered in the order which it was sent

ARP – Address Resolution Protocol
n	Use the IP Address to get the MAC Address
n	MAC address is 48 bit
n	IP address is 32 bit
n	Only broadcast to network first time, otherwise stores IP and MAC info in table

RARP – Reverse Address Resolution Protocol
n	Use the MAC Address to get the IP Address
n	RARP Server tells diskless machines IP Address

ICMP – Internet Control Message Protocol
n	Management Protocol and messaging service provider for IP.
n	Sends messages between network devices regarding the health of the network.
n	Ping is ICMP packet
n	Ping checks if a host is up and operational

TCP/IP Does not define Physical Standards it uses existing ones

Other TCP/IP Protocols
n	Telnet – Terminal Emulation (No File Transfer)
n	FTP – File Transfer Protocol – (Can not execute files)
n	TFTP – Trivial FTP – no directory browsing capabilities, no authentication (it is unsecure), can only send and receive files.
n	Some sites choose not to implement TFTP due to the inherent security risks. 
n	TFTP is an UDP-based file transfer program that provides no security.
n	NFS – Network File Sharing
n	SMTP – Delivers emails
n	LDP – Line Printer Daemon – with LPR enables print spooling
n	X-Windows – for writing graphical interface application
n	SNMP – Simple Network Management Protocol
n	Provides for the collection of network information by polling the devices on the network from a management station.
n	Sends SNMP traps (notification) to MIBS Management Information Bases
n	Bootstrap (BootP) protocol – Diskless boot up.  BootP server hears the request and looks up the client’s MAC address in its BootP file. It’s an internet layer protocol.

Security Enhanced Protocols (Two types)
Security enhancements to telnet such as remote terminal access and secure telnet
Security enhancements to Remote Procedure Call such as Secure RPC Authentication

Following Security Protocols:
At the Application Layer (OSI Model)
SET – Secure Electronic Transaction
n	Originated by Visa and MasterCard
n	Being overtaken by SSL

SHTTP -  Secure HTTP
n	Early standard for encrypting HTTP documents
n	Also being overtaken by SSL

At the Transport Layer (OSI Model)
SSH-2
n	SSH has RSA Certificates
n	Supports authentication, compression, confidentiality, and integrity
n	DES Encryption
n	Because Secure Shell (SSH-2) supports authentication, compression, confidentiality, and integrity, SSH is used frequently for Encrypted File Transfer 

SSL – Secure Socket Layer
n	Contains SSL record protocol and SSL Handshake Protocol
n	Uses symmetric encryption and public key for authentication
n	MAC – Message Authentication Code for Integrity

SKIP – Simple Key Management for Internet Protocol
Similar to SSL – no prior communication required

Firewalls
Packet Filtering Firewall - First Generation
n	Screening Router
n	Operates at Network and Transport level
n	Examines Source and Destination IP Address
n	Can deny based on ACLs
n	Can specify Port

Application Level Firewall - Second Generation
n	Proxy Server
n	Copies each packet from one network to the other
n	Masks the origin of the data
n	Operates at layer 7 (Application Layer)
n	Reduces Network performance since it has do analyze each packet and decide what to do with it.
n	Also Called Application Layer Gateway

Stateful Inspection Firewalls – Third Generation
n	Packets Analyzed at all OSI layers
n	Queued at the network level
n	Faster than Application level Gateway

Dynamic Packet Filtering Firewalls – Fourth Generation
n	Allows modification of security rules
n	Mostly used for UDP
n	Remembers all of the UDP packets that have crossed the network’s perimeter, and it decides whether to enable packets to pass through the firewall.

Kernel Proxy – Fifth Generation
n	Runs in NT Kernel
n	Uses dynamic and custom TCP/IP-based stacks to inspect the network packets and to enforce security policies.
 

Firewall Architectures:

Packet Filtering Routers:
n	Sits between trusted and untrusted networks
n	Uses ACLs
n	ACLs can be manually intensive to maintain
n	Lacks strong user authentication
n	ACLs can degrade performance
n	Minimal Auditing

Screened Host Firewall:
n	Employs packet filtering and Bastion Host
n	Provides network layer (packet filtering) and 
application layer (proxy) services
n	Penetration requires getting by external router 
(packet filtering) and Bastion Host (proxy).

Dual Homed Host Firewall
n	Contains two NICs
n	One connected to the local “trusted” network
n	One connected to the external “untrusted” network
n	Blocks or filters traffic between the two.  
n	IP forwarding is disabled

 
Screened Subnet Firewall
n	One of the most secure
n	Two packet filtering routers and a Bastion Host
n	Provides network layer (packet filtering) and 
application layer (proxy) services
n	Provides DMZ
n	Complex configuration

SOCKS Server
n	Circuit level proxy server
n	Requires SOCKS client on all machines
n	Used to manage outbound Internet access
n	IT Overhead intensive

NAT – Network Address Translation

3 Private IP Address Ranges – Global Nonroutable Addresses
10.0.0.0 to 10.255.255.255
172.16.0.0 to 172.31.255.255
192.168.0.0 to 192.168.255.255
n	Class A addresses are for large networks with many devices. 1-127 
n	Class B addresses are for medium-sized networks. 128-191 
n	Class C addresses are for small networks (fewer than 256 devices). 192-223 
n	Class D addresses are multicast addresses.

Virtual Private Networks:
n	Secure connection between two nodes using secret encapsulation method.
n	Secure Encrypted Tunnel – encapsulated tunnel (encryption may or may not be used)
n	Tunnel can be created by the following three methods:
n	Installing software or agents on client or network gateway.
n	Implementing user or node authentication systems.
n	Implementing key and certificate exchange systems.

VPN Protocol Standards:

PPTP – Point-to-Point Tunneling Protocol
n	Works at the Data Link Layer
n	Single point to point connection from client to server
n	Common with asynchronous connections with NT and Win 95

L2TP - Layer 2 Tunneling Protocol
n	Combination of PPTP and earlier Layer 2 Forwarding Protocol (L2F)
n	Multiple protocols can be encapsulated within the L2TP
n	Single point to point connection from client to server
n	Common with Dial up VPNs

IPSec
n	Operates at the network layer
n	Allows multiple and simultaneous tunnels
n	Encrypt and authenticate IP data
n	Focuses more on Network to Network Connectivity

VPN Devices
n	Hardware and Software devices that utilize VPN Standards
n	Two types: IPSec Compatible and Non-IPSec Compatible

IPSec Compatible
n	Installed on a networks perimeter and encrypt traffic between the two
n	Because IPSec only work with IP
n	Operate at Network Layer
n	Two Modes:
n	Tunnel Mode – entire packet is encrypted and encases in IPSec packet
n	Transport Mode – Only datagram is encrypted leaving IP address visible.
n	Datagram: A self-contained, independent entity of data carrying sufficient information to be routed from the source to the destination.

Non-IPSec Compatible
n	Common non-IPSec compatible include SOCKS, PPTP and SSH
n	SOCKS is not traditional VPN protocol but is robust and operates at Application Layer.
n	PTP implemented in Win95 and NT
n	Multiprotocol and uses PAP and CHAP user authentication.
n	Compresses Data
n	End-to-End encryption
n	Secure Shell SSH-2
n	Not strictly VPN but can be used as one with Terminal Session

Firewall Based VPNs
n	Frequently available with Third Generation (Stateful Inspection) Firewalls
n	Operate at the Application layer
n	Performance degradation is often a problem

Data Networking Basics

Data Network Types:
n	Local Area Network (LAN)
n	Wide Area Network (WAN)
n	Internet, Intranet, and Extranet

Local Area Networks – LAN
n	Discrete network for limited geographical area like a building or a single floor
n	Two most popular LANs are:
n	CAN - Campus Area Network – connects multiple buildings with each other over switched backbone
n	MAN – Metropolitan Area Network – LAN over a city wide metropolitan area.
n	Both CAN and MAN can have a connection to WAN

Wide Area Networks - WAN
n	Network of sub networks that interconnect LANs over large geographic areas.
n	WAN is basically everything outside of LAN

Internet
n	The Internet is a WAN originally funded by the DOD
n	Uses TCP/IP

Intranet
n	Internet like logical network that uses a companies internal physical network structure
n	More security and control than Internet
n	Uses Internet tools like browsers.

Extranet
n	Extranet can be accessed by users outside of the company, (i.e. vendors and partners) but not the general public.
n	Includes some type of authentication or encryption

Asynchronous vs. Synchronous Communications
n	Asynchronous is basis of modems and dial up remote access.   Must operate at same speed. 
n	Start and stop bits mark the beginning and the end of each transfer.
n	Synchronous is very high speed, governed by electronic clock timing signals.

Common Data Network Services:

Files Services – Share data files and subdirectories on file server

Mail Services – send and receive mail internally and externally

Print Services – Print documents to shared printers

Client/ Server Services – Allocate computing resources among workstations

Domain Name Service – Matches Internet Uniform Resource Locator (URL) with the actual IP address of the server providing the URL.   Maps host names to IP Addresses.  The Domain Name System (DNS) is a global network of servers that provide this service.

Data Networking Technologies:

LAN Cabling Types:

Twisted Pair Cable
n	Relatively slow speed
n	Two insulated wires can be shielded (STP) or unshielded (UTP)
n	UTP is a four-pair medium comes in several categories
n	UTP can be easily tapped by eavesdroppers than the other cable types.
n	Category based on how tightly wound the wires are, tighter the wind the higher the rating and resistance to interference.
n	Cat 1 UTP– was used for telephone lines not good for data.
n	Cat 2 UTP – up to 4 MBps
n	Cat 3 UTP – Used for 10BaseT networks up to 10 MBps
n	Cat 4 UTP – Used in Token Ring Networks up to 16 MBps
n	Cat 5 UTP  - Current UTP standard for new installations up to 100 MBps
n	Cat 6 UTP – up to 155 MBps
n	Cat 7 UTP – up to 1 GBps

Coaxial Cable
n	Hollow outer conductor surrounds inner wire conductor.  Currently two types in LANs
n	50-ohm Cable for digital signaling
n	75-ohm Cable for analog signaling and high speed digital signaling
n	Coax is more expensive but is more resistant to Electromagnetic Interference (EMI).
n	Used rarely except in Broadband communications
n	Comes in two types:
n	Thinnet – (RG58)
n	Thicknet – (RG8 or RG11)
n	Two common types of coaxial transmission methods:
n	Baseband – The cable carries a single channel
n	Broadband – cable carries several channels such as data, voice, audio, and video

Fiber Optic Cable
n	Conducts modulated light transmission
n	Light waves are faster and travel greater distances
n	Difficult to tap
n	Resistant to EMI
n	Usually connects backbones in larger networks
n	Can be used to connect workstations to the network.
n	Expensive to install and to terminate.

LAN Transmission Protocols:
n	Rules for communication between computers on a LAN
n	Formatting of the data frame, the timing and sequencing of packet delivery, and resolution of error states.

Carrier Sense Multiple Access (CSMA) 
n	Foundation of Ethernet Protocol.  
n	Workstation continuously monitors the line waiting until it thinks it is free.  
n	If the workstation doesn’t receive an acknowledgement from the destination to which it sent the packet, it assumes a collision has occurred and it resends the packet. 
n	Persistent Carrier Sense - Unless receives acknowledgement it will resend.
n	Nonpersistent Carrier Sense – waits random amount of time and resends.

CSMA/CA - Carrier Sense Multiple Access Collision Avoidance – Workstations connected to two coax cables, one to send and one to receive data.

CSMA/CD - Carrier Sense Multiple Access Collision Detection – Ethernet
If the host detects another signal while transmitting it will send a jam signal causing all nodes to stop sending data.  Nodes wait to resend.  Designed to avoid collisions.

Polling – a primary workstation polls another at a predetermined time to determine if it has data to transmit.  Primary must give permission to others to transmit.

Token passing
n	Token Ring and FDDI and ARCnet
n	Cannot transmit without the token 
n	Each station can hold token for maximum predetermined amount of time

LAN Transmission Methods: refer to the way packets are sent on the network
n	Unicast – from single source to single destination
n	Multicast  - source copied and sent to multiple destinations
n	Broadcast - source copied and sent to all nodes on the network

LAN Topologies Five common topologies: defines the manner in which the network devices are organized to facilitate communications.
Bus 
n	All transmissions travel full length of the cable and received by all other stations.  
n	Single point of failure in the cable.  
n	If one of the links between any of the computers is broken, the network is down.
n	Primarily Ethernet.
n	These networks were originally designed to work with more sporadic traffic.

Ring 
n	Unidirectional transmission links form closed loop.  
n	Token Ring and FDDI.
n	Similar to the Star topology, however there’s a device called a Multistation Access Unit (MAU).
n	MAU works the same as a hub, but with Token Ring networks instead of Ethernet networks.
n	These networks were originally designed to serve large, bandwidth-consuming applications.



Star 
n	Nodes connected to a central LAN or a junction box called a hub or a concentrator at the center of the network.
n	Ads: reliability 
n	Ring and Bus often use Star as physical connection.

Tree – branches can have multiple nodes.

Mesh – all nodes connected to every other node.

LAN Media Access Methods (Physical and Data Link Layers): control the use of a network.
Ethernet – 802.3
n	Ethernet – uses CSMA/CD – Designed for sporadic traffic
n	Ethernet defines a bus topology with three different cabling standards
n	Thinnet – 10Base2 – coax with segments up to 185 meters.
n	Thicknet – 10BaseS – coax with segments up to 500 meters.
n	UTP – Unshielded Twisted Pair – all devices connected to a hub or switch 10BaseT 10 Mbps, 100BaseT 100 Mbps and 1000BaseT 1 GBps

ARCnet – 802.5
n	Early LAN technologies
n	Uses token passing in a Star topology on coax cable.

Token Ring
n	Second to Ethernet
n	All end stations connected to a Multistation Access Unit (MSAU)
n	One station is designated as the Active Monitor
n	If a transmitting station fails, the Active monitor will remove the token and generate a new one.

Fiber Distributed Data Interface – FDDI
n	Dual token ring LAN at 100 MBps on Fiber 
n	Dual counter rotating rings only one active at a time
n	Operates over long distances with minimal interference
n	Predictable delays, deterministic
n	Permits several tokens to be present at a time
n	Expensive and requires expertise
n	Copper Distributed Data Interface (CDDI) – can be used with UTP cable but subject to interference and length issues associated with Copper.

LAN Devices
Repeaters – amplify signal, no added intelligence, no filtering – Physical Layer (1)
Hubs – used to connect multiple LAN devices, no added intelligence – Physical Layer (1)
Bridges – Amplify signal, add some intelligence.  A bridge forwards the data to all other network segments if the Media Access Control (MAC) or hardware address of the destination computer is not on the local network segment.  Automatically forwards all broadcast traffic.  Does not use IP address because IP is contained in the Network Layer (3)  – Data Link Layer (2)
Switches – Will only send data to the port where the destination MAC address is, not to all ports.  Primarily operate at the Data Link Layer (2), although extremely fast layer 3 devices combining switching and routing are being used.
Routers – router opens packet and looks at either the MAC or IP address only forwards to the network that it is destined.    Operates at Network Layer (3)
Gateways – primarily software, can be multi-protocol, can examine entire packet.
Asynchronous Transfer Mode (ATM) Switches – Used in WANs and CANs.  Use cell relay technology.
LAN Extenders – remote access multi layer switch connected to host router, filters based on MAC address or Network Layer protocol, not capable of firewalling.

WAN Technologies
Rules for communicating between computers on a WAN
Communications between large disparate networks.

Private Circuit Technologies
Evolved before packet switching networks.  Dedicated analog or digital point-to-point connection.  Serial Line Internet Protocol (SLIP), Point-to Point protocol (PPP), ISDN, xDSL.

n	Dedicated Line – indefinitely and continuously reserve for transmissions.
n	Leased Line – Type of dedicated line leased from carrier.

Types and Speeds of Leased Lines:
n	Digital Signal Level 0 – DS-0 – single channel at 64KBps on a T1
n	Digital Signal Level 1 – DS-1 – 1.544 MBps in US on a T1 and 2.108 MBps in Europe on a E1
n	Digital Signal Level 3 – DS-3 – 44.736 MBps on a T3

n	T1 – Transmits DS-1 data at 1.544 MBps on telephone switching network
n	T3 – Transmits DS-3 data at  44.736 MBps on telephone switching network

n	E1 – predominately used in Europe carries data at 2.108 MBps
n	E3 - predominately used in Europe carries data at 34.368 MBps

SLIP - Serial Line Internet Protocol – developed in 1984 to support TCP/IP over low speed serial interfaces.  Using Windows NT RAS, NT computers can use TCP/IP and SLIP to communicate to remote hosts.

PPP - Point-to Point protocol – over dial up and dedicated links, includes login, password, and error correction.  Operates at the Data Link Layer (2)  and uses CHAP and PAP.

ISDN - Integrated Services Digital Network -  integration of digital telephony and data transport.  Digitization of the telephone network, allowing voice, data, etc.  Overtaken by DSL.


xDSL - Digital Subscriber Line – uses existing twisted pair telephone lines. 
n	ADSL – Asymmetric  Digital Subscriber Line more bandwidth downstream from 1.5 to 9 MBps with upstream 16 to 640 KBps.  ADSL works at 18,000 feet lengths, theoretical and 14,400 practical over single copper twisted pair.
n	SDSL - Single-line (Symmetric) Digital Subscriber Line provides from 144 KBps up to 1.544 MBps both down and up, depending on distance, over single copper twisted pair, works at 10,000 feet lengths.
n	HDSL – High-Rate Digital Subscriber Line - 1.544 MBps both down and up over two copper twisted pair.  Provides T1 speeds.  Can do 2.048 MBps on three copper twisted pair.
n	VDSL – Very-high Rate Digital Subscriber Line – 13-52 MBps down and 1.5 MB to 2.3 MBps upstream over single copper twisted pair operating range 1,000 – 4,500 feet

Circuit Switched vs. Packet Switched

Circuit Switched
n	Defined as a switching system in which a physical circuit path must exist for the duration of the transmission
n	Physical permanent connections from one point to another
n	Older technology than Packet Switching
n	Phone companies use this a lot


Packet Switched
n	Create virtual circuits used as needed and reduce cost.  
n	Defined as a switching system where nodes share bandwidth by sending small packets.
n	Each packet sent to the next destination by the router.  
n	Packets reassembled based on original sequence

Message switching – Message sent from node to node and stored at each node until forwarding path is available

Packet Switching Technologies – X.25, Link Access Procedure Balance (LABP), Frame Relay, Switched Multimegabit Data Service (SMDS), Asynchronous Transfer Mode (ATM), Voice over IP (VoIP)
 
X.25
n	First packet switching network
n	Supports Switched Virtual Circuits (SVCs) and Permanent Virtual Circuits (PVCs)
n	Designed to operate effectively regardless of the type of systems connected to
n	Currently much more predominant overseas than in the US

Link Access Procedure Balance (LAPB)
n	Designed for use with X.25
n	Defines frame types
n	Can retransmit, exchange and detect out of sequence frames or missing frames.

Frame Relay
n	High performance WAN protocol
n	Operates at Physical and Data Link Layers (1 and 2)
n	Originally designed for ISDN
n	Replaces X.25 and LAPB
n	Simple and fast, no error correcting
n	Supports Switched Virtual Circuits (SVCs) and Permanent Virtual Circuits (PVCs)
n	Not available everywhere

Switched Multimegabit Data Service (SMDS)
n	High Speed over public switched networks
n	Connectionless bandwidth on demand

Asynchronous Transfer Mode (ATM)
n	High bandwidth, low delay
n	Uses switching and multiplexing
n	Uses 53 byte fixed size cells instead of frames
n	Can allocate bandwidth on demand
n	Taking place of FDDI in Campus Backbone

Voice Over IP
n	Combines media types (voice, video, data, audio) into one IP packet
n	Provides benefits in cost, performance and interoperability
n	Very new but far reaching potential

Other Important WAN Protocols

Synchronous Data Link Control (SDLC) 
n	Uses polling access method for mainframes
n	Based on dedicated leased line
n	Evolved into HDLC and LAPB
n	Operates at Data Link Layer (2)

High-Level Data Link Control (HDLC)
n	Derived from SDLC
n	Specifies data encapsulation method on synchronous serial links
n	Operates at Data Link Layer (2)

High Speed Serial Interface
n	Defines the electrical and physical interfaces to be used by DTE/DCE
n	Operates and the Physical Layer (1)

WAN Devices

Routers – router opens packet and looks at either the MAC or IP address only forwards to the network that it is destined.    Operates at Network Layer (3)

Multiplexors -  MUX enables more than one signal to be sent out over one physical circuit

WAN Switches – multi-port network devices operate at the Data Link Layer (2).  Typically switch Frame Relay, X.25 and SMDS

Access Servers – provides dial in and dial out access connections to a network.  Typically asynchronous.

Modems – interprets digital and analog signals, transmits over voice grade telephone lines.

Channel Service Unit (CSU)/Data Service Unit (DSU) – used to terminate the physical interface on a DTE device such as a terminal.

Remote Access Technologies
Provide remote user (employee, vendor, partner) access into the network while maintaining C.I.A. (Confidentiality, Integrity, Availability)

Benefits of Remote Access:
n	Reducing costs by replacing dedicated network lines
n	Providing employees flexible work styles, Telecommuting
n	Building efficient ties with vendors, partners, suppliers and employees.


Remote Access Types – Many common with WAN protocols.

Asynchronous Dial up Access
n	How most people access Internet
n	Use existing public switched phone network to access ISP

ISDN - Integrated Services Digital Network
n	Carries voice, data over telephone networks
n	Two Interface Types
n	BRI – Basic Rate Interface composed of two B channels and one D Channel
n	PRI – Primary Rate Interface composed of a single 64 KBps D channel plus 23(T1) or 30 (E1) channels

xDSL - Digital Subscriber Line
n	Uses existing twisted pair telephone lines. 

Cable Modems
n	High speed access from the cable company
n	Users share the Coax connection
n	Throughput varies depending on number of users
n	Considered insecure because local segment is not filtered or firewalled (Says Who?)

Wireless Technology
n	Fastest Growing area of connectivity
n	Encryption is being developed
n	802.11a – 5 Ghz wireless - very soon
n	802.11b – 2.4 Ghz currently most popular up to 11 MBps
n	802.11g – 2.4 Ghz but faster than 802.11b
n	WEP – Wired Equivalency Protocol – up to 128-bit WEP
n	WAP - Wireless Access Point
n	SSID – Service Set Identifier – Network Name
n	Use encryption, VPN, treat as external connection, directional antenna

Secure Remote Access Methods:
Restricted Address
n	Filtering by source IP address
n	Node authentication not user authentication

Caller ID 
n	Caller ID checks incoming number against approved list
n	Very commonly used, hard to defeat
n	Hard to administer for traveling users

Call Back
n	Caller supplies password or identifier and hangs up
n	System dials back number listed for the user
n	Hard to administer for traveling users

Remote Identification and Authentication
n	Verify who is remotely communication.   
n	Identification  - Who
n	Authentication – Verify and Trust

Remote Node Security Protocols:
Password Authentication Protocol (PAP)
n	Remote security protocol.  Provides Identification and Authentication.
n	Uses static replayable password for authentication (now considered weak)
n	Does not encrypt the User ID or Password

Challenge Handshake Protocol (CHAP)
n	Next evolution of PAP uses stronger authentication
n	Nonreplayable Challenge/Response
n	Verifies Identity of the node
n	Often used to enable network-to-network communication
n	Commonly used by remote access servers and xDSL, ISDN, and cable modems

Remote Access Authentication Systems:
n	TACACS – Terminal Access Controller Access Control System (TCP)
n	TACACS+  – includes the use of two factor authentication
n	RADIUS – Remote Access Dial-In User Service (UDP)

TACACS – Terminal Access Controller Access Control System
n	Provides remote authentication and related services
n	User password administered in a central database rather than in individual routers
n	TACACS enabled network device prompts for user name and static password
n	TACACS enabled network device queries TACACA server to verify password
n	Does not support prompting for password change or use of dynamic tokens

TACACS+ Terminal Access Controller Access Control System Plus
n	Proprietary CISCO enhancement
n	Two factor Authentication
n	User can change password
n	Ability to use secure tokens
n	Better Audit Trails


RADIUS – Remote Access Dial-In User Service 
n	Offers similar benefits to TACACS+
n	Often used as a stepping stone to TACACS+
n	Radius Server contains dynamic password and network service access information (Network ACLS)
n	Radius is a fully open protocol, can be customized for almost any security system
n	Can be used with Kerberos and provides CHAP remote node authentication
n	Except does not work with:
n	Apple Talk Remote Access Resolution Protocol
n	NetBios Frame Protocol Control Protocol
n	Netware Asynchronous Services Interface
n	X.25 PAD Connection

Does not provide two-way authentication and is not used for router-to-router authentication.





 
Domain 4 – Cryptography

Purpose of Cryptography is to protect information from being read and understood by anyone except the intended recipient.

In practice encryption can be a function of time, the effort and time required for an unauthorized person is so large it is impractical.  By the time it is decrypted it is of little value.

Block Cipher – Breaks the plaintext into blocks and encrypts each with the same algorithm

Cipher – Cryptographic transformation operates on the characters or bites

Ciphertext or Cryptogram – unintelligible message

Clustering – plaintext message generates identical ciphertext using the same algorithm but different keys

Codes – A cryptographic transformation that operates at the word or phrase level

Cryptanalysis – act of obtaining plaintext or key from ciphertext

Cryptographic Algorithm – Step-by-step procedure used to encipher plaintext and decipher ciphertext

Cryptography – Art and Science of hiding the meaning of communication

Cryptology – encompasses cryptography and cryptanalysis

Cryptosystem – set of transformations from message space to ciphertext space

Decipher - to undo cipherment process

Encipher – to make a message unintelligible to all except recipient

End-to-end encryption – Encrypted information that is sent from sender to receiver

Exclusive Or
n	Boolean Operation 
n	Indicated by XOR
n	Indicated by symbol  
n	Easily implemented in hardware
n	0+0=0, 0+1=1, 1+1=0, 1+1=0

Input A	Input B	Output T
0	0	0
0	1	1
1	0	1
1	1	0

n	XOR operated on the bit level
n	XOR the plain text (byte level) with the keystream source
n	Can be reversed by simple XOR of output plus keystream.
n	A XOR B = T
n	T XOR B = A

Key – cryptovariable
n	Information or sequence that controls enciphering and deciphering of message


Link Encryption
n	Each entity has key in common with two neighboring nodes.
n	Node 1 –Encrypts with key A
n	Node 2 – Decrypts with key A and encrypts with key B
n	Node 3 – Decrypts with Key B and encrypts with Key C

One time pad
n	Encryption with key K with components k1, k2,…kn, the encipherment uses each component of k to encrypt message M with components m1, m2,…mn.  
n	The Key is the same length as the Message
n	Key only used once and never again
n	Key must be completely random
n	Not very practical
n	Used 
n	Invented 1917 by the US Army Signal Corps and AT&T

Plaintext – a message in clear text

Steganogrophy
n	Secret communication of a message where communication is hidden
n	Example – last bit of each pixel in an image file contains bit of a message.

Work Function (Factor)
n	Difficulty in recovering plain text from ciphertext as a factor of time and cost
n	Systems security is directly proportional to the work function
n	Work function should be commensurate with the value of the data

History of Cryptography
Traced back to the Egyptians in 3000B.C.

Scytale
n	used by Spartans in 400B.C. – wrap message around wooden dowel
n	diameter and length are the keys to the cipher.

Caesar cipher
n	Monoalphabetic substitution – only used one alphabet
n	Specifically - Involved shifting the alphabet three letters
n	Known as C3 (Caesar shift 3 places)

Cipher Disks
n	Two concentric disks with letters on the edge
n	Can be used to match up letters

Arabs invented cryptanalysis
n	Arab philosopher al-Kindi wrote Manuscript on Deciphering Cryptographic Messages

Thomas Jefferson - disks
n	1790 developed device with 26 disks that could be rotated individually
n	Message would assembled by lining up the disks to the alignment bar
n	Then the bar was rotated a given angle and the resulting letters were the cipher text
n	The angle of rotation of the alignment bar was the key

Disks used extensively during the civil war

UNIX – ROT13 shift the alphabet 13 places

Hagelin Machine
n	Developed in 1920 by Boris Hagelin – Stockholm Sweden
n	Known as the M-209 in the US

1920’a Herbert O. Yardley was in charge of U.S. MI-8 (a.k.a. the Black Chamber)
n	Cracked codes of a number of Nations
n	Gave U.S edge in Japanese negotiations in 1921-1922
n	U.S. State Department shut down MI-8
n	Upset, Yardley published book The American Black Chamber 1931
n	Japanese got new codes
n	Yardley is father of American Cryptology

Japanese Purple Machine
After Yardley William Friedman resumed cryptanalysis for U.S. Army
Broke the new Japanese cipher.
U.S. Navy broke the Purple Machine naval codes during World War II

German Enigma Machine
n	Polyalphabetic substitution cipher - using mechanical rotors
n	Developed in 1919 by Dutchman Arthur Scherbius obtained US Patent for Berlin firm
n	Polish cryptanalyst broke the three-ring system with card file of all 6 x 17,576 possible rotor positions
n	1938 German went to six rings
n	In 1938 Poles and French developed the “Bombe” there own Enigma machine
n	British took over in 1940 and by 1943 British and US had high speed “bombe”
n	Disks have 26 contacts on each side, to communicate with each neighboring disk one of them makes contact with the other disk
n	Also rotates the disks after encryption of each letter 
n	Rotates next highest rotor like a “gas pump” – polyalphabetic
n	Other rotor machines – German Enigma, Japanese Red, Japanese Purple and American SIGABA  “Big Machine”

Cryptographic Technologies
Symmetric Key - (Private Key or Secret Key) 
Asymmetric Key – (Public Key)

Public Key cannot derive the private Key
Private Key Cryptography is 1,000 times faster than public key cryptography

Vigenere Polyalphabetic Cipher
n	Caesar is a subset of the Vigenere Polyalphabetic Cipher
n	Vigenere used 26 alphabets
n	Each letter of the message corresponds to a different alphabet
n	Subject to guessing the period, when the alphabet changes

Modulo returns the remainder over the modulo value
C=(M+b) mod N
Where 
C = Cipher Text
M= Message
B = fixed integer
N = size of alphabet



Transposition – Permutation
n	Columnar Transposition – write the message vertically and read horizontally
n	Can be attacked through frequency analysis

Vernam Cipher - One time pad, random set of non-repeating characters
Book or Running Key Cipher
n	Using text from a book as the key and performing modulo26 addition on it.
n	Would use specific line and page number

Codes - Deal with words and phrases and represent them with other numbers or letter
Concealment cipher: Every X number of words within a text, is a part of the real message.

Steganogrophy
n	Hiding the existence of the message.
n	A digital watermark  would be used to detect copying of digital images

Secret Key Cryptography – Symmetric Key
n	Sender and receiver both know the key
n	Encrypt and decrypt with the same key
n	Secret key should be changed frequently
n	Requires secure distribution of keys – by alternate channel
n	Ideally only used once
n	Secret Key Cryptosystem does have both public and private information
n	Public
n	Algorithm for enciphering plaintext
n	Possibly some plaintext and cipher text
n	Possibly encipherment of chosen plaintext
n	Private
n	The KEY
n	One cryptographic transformation out of many possible transformations
n	Large keys like >128 bit are very hard to break
n	Very fast
n	Sender requires different key for each receiver
n	Time stamps can be associated to the key so valid only during time window (counters replay)
n	No Authentication or repudiation
n	Best known is DES developed by IBM in 1970’s for commercial use

DES – Data Encryption Standard
n	Derived in 1972 as derivation of Lucifer algorithm developed by Horst Fiestel at IBM
n	Patented in 1974 - Block Cipher Cryptographic System
n	Commercial and non-classified systems
n	DES describes the Data Encryption Algorithm DEA
n	Federal Information Processing Standard FIPS adopted DES in 1977
n	Re-certified in 1993 by National Institute of Standards and Technology but will be replaced by AES Advanced Encryption Standard by Rijndael.
n	DES uses 64 bit block size and 56 bit key, begins with 64 bit key and strips 8 parity bits
n	DEA is 16 round cryptosystem designed for implementation in hardware
n	56 bit key = 256 or 70 quadrillion possible keys
n	Distributed systems can break it.  U.S. Government no longer uses it
n	Triple DES – three encryptions using DEA are now being used until AES is adopted

n	DES uses confusion and diffusion as suggested by Claude Shannon
n	Confusion conceals statistical connection
n	Accomplished through s-boxes
n	Diffusion spread the influence of plaintext character over many ciphertext characters
n	Accomplished through p-boxes

DES Operates in four modes
n	Electronic Code Book (ECB)
n	Cipher Block Chaining (CBC)
n	Cipher Feedback (CFB)
n	Output Feedback (OFB)

Electronic Code Book 
n	Native encryption mode
n	Provides the recipe of substitutions and permutations that will be performed on the block of plaintext. 
n	Data within a file does not have to be encrypted in a certain order. 
n	Used for small amounts of data, like challenge-response, key management tasks. 
n	Also used to encrypt PINs in ATM machines.

Cipher Block Chaining 
n	Each block of text, the key, and the value based on the previous block is processed in the algorithm and applied to the next block of text.

Cipher Feedback 
n	The previously generated ciphertext from the last encrypted block of data is inputted into the algorithm to generate random values. 
n	These random values are processed with the current block of plaintext to create ciphertext. 
n	This mode is used when encrypting individual characters is required.

Output Feedback 
n	Functioning like a stream cipher by generating a stream of random binary bits to be combined with the plaintext to create ciphertext. 
n	The ciphertext is fed back to the algorithm to form a portion of the next input to encrypt the next stream of bits.

DES has been broken with Internet network of PC’s 

DES is considered vulnerable by brute force search of the key – replaced by triple DES and AES

Triple DES
n	Double encryption is subject to meet in the middle attack
n	Encrypt on one end decrypt on the other and compare the values
n	So Triple DES is used
n	Can be done several different ways:
n	DES – EDE2 (encrypt key 1, decrypt key 2, encrypt key 1)
n	DES – EE2 (encrypt key 1, encrypt key 2, encrypt key 1)
n	DES –EE3 (encrypt key 1, encrypt key 2, encrypt key 3) - most secure

n	Advanced Encryption Standard
n	Block Cipher that will replace DES
n	Anticipated that Triple DES will remain approved for Government Use
n	AES announced by NIST in January 1997 to find replacement for DES
5 Finalists
n	MARS
n	RC6
n	Rijndael
n	Serpent
n	Blowfish



October 2, 2000 NIST Selected Rijndael
2 Belgian Cryptographers Dr. Daeman and Dr. Rijmen
Will be used by government for sensitive but unclassified documents

Rijndael Block Cipher
n	Resistance to all known attacks
n	Design Simplicity
n	Code compactness and speed on wide variety of platforms
n	Iterative block cipher with variable block length and key lengths that can be independently chosen as 128, 192 or 256 bits.
n	3.4 x 1038 possible 128 bit key combinations
n	6.2 x 1057 possible 192 bit key combinations
n	1.1 x 1077 possible 256 bit key combinations
n	Intermediate cipher result is called “state” that transformations operate on
n	Does not use Feistel transposition structure from DES
n	Uses round transformation of 3 layers
n	Non-linear layer
n	Linear mixing layer
n	Key addition layer
n	Suitable for High Speed Chips and compact co-processor on smart cards

Twofish
n	128 bit blocks in 16 rounds, up to 256 bit keys
n	Developed by Counterpane based on Blowfish (also by Counterpane) - Bruce Schnier
n	Employs whitening before first round and after second round
n	Need to break whitening keys in addition to Twofish key
n	Transposition

IDEA Cipher - International Data Encryption Algorithm
n	64 bit block, 8 rounds, and 128 bit keys
n	Used in PGP
n	Much more difficult than DES

RC5 – Family of algorithms
n	Developed by Ronald Rivest in 1994
n	32, 64 or 128 bit blocks, up to 0 to 255 rounds, 0 to 2048 bit keys
n	RSA patented in 1997

Public Key Cryptography
n	Employee private and public key
n	Public made available to anyone wanting to encrypt a message
n	Private key is used to decrypt
n	Public Key cannot decrypt the message it encrypted
n	Ideally private key cannot be derived from the public key
n	The other can decrypt a message encrypted by one of the keys
n	Private key is kept private

n	Possible through the application of one-way functions.  Easy to compute in one direction but difficult to compute the other way
n	In order to be useful should have a trap door, a secret mechanism that enables you to accomplish the reverse function in a one way function
n	1,000 to 10,000 times slower than secret key encryption
n	Hybrids use public key to encrypt the symmetric key
n	Important algorithms Diffie-Helllman RSA, El Gamal, Knapsack, Elliptic Curve

RSA
n	Rivest, Shamir and Addleman
n	Based on difficulty of factoring a number which is the product of two large prime numbers, may be 200 digits each.
n	Can be used for Encryption, key exchange, and digital signatures

Diffie-Hellman
n	Exchange secret keys over insecure medium without exposing keys
n	Without additional session key
n	Primarily key exchange

El Gamal
n	Extended Diffie-Hellman to include signatures and encryption

Merkle-Hellman Knapsack
n	Having set of items with fixed weights
n	Determining which items can be added in order to obtain a given total weight
n	Illustrated using Super increasing weights (all weights greater than sum of previous)

Elliptic Curve
n	Elliptic curve discrete logarithm are hard to compute than general discrete logarithm
n	Smaller key size same level of security
n	Elliptic curve key of 160 bits = RSA of 1024 bits
n	Suited to smart cards and wireless devices (less memory and processing)
n	Digital signatures, encryption and key management

Public Key Cryptosystem Algorithms
n	Factoring of Large Prime Numbers
n	RSA
n	Finding the discrete logarithm in a finite field
n	El Gamal
n	Diffie-Hellman
n	Shnorrs signature Algorithm
n	Elliptic Curve
n	Nybergrueppels signature algorithm

Asymmetric and Symmetric Key Comparisons

Asymmetric Key	Symmetric Key
512 bits	64 bits
1792 bits	112 bits
2304 bits	128 bits

Purpose of Digital Signatures
n	To detect unauthorized modifications and to authenticate identity and non-repudiation.
n	Generates block of data smaller than the original data
n	One way hash functions
n	One way has produces fixed size output (digest)
n	No two messages will have same digest
n	One way no getting original file from hash
n	Message digest should be calculated using all of original files data

n	After message digest is calculated it is encrypted with senders private key
n	Receiver decrypts using senders public key, if it opens then it is from the sender.
n	Then receiver computes message digest of sent file if hash is the same it has not been modified

Digital Signal Standard (DSS) and Secure Hash Standard (SHS)
n	Enables use of RSA digital signature algorithm or DSA –Digital Signature Algorithm (based on El Gamal)
n	Both use The Secure Hash Algorithm to compute message digest then processed by DSA to verify the signature.  Message digest is used instead of the longer message because faster.

SHA-1 - Secure Hash Algorithm produces 160 bit digest if message is less than 2^64 bits.
n	It is computationally infeasible to find message from message digest
n	It is computationally infeasible to find to different messages with same message digest 
n	Padding bits are added to message to make it a multiple of 512

MD5
n	Developed by Ronald Rivest in 1991
n	Produces 128 bit message digest

Hashed Message Authentication Code (HMAC)
n	Uses key to generate a Message Authentication Code which is used as a checksum

Birthday Attack
n	You in a room with better than 50/50 chance of another person having your birthday?  Need 253 people
n	You in a room with better than 50/50 chance of two people having the same birthday?  Need 23 people

Cryptographic Attack

Brute Force Attack - try every possible combination
Known Plain Text – attacker has copy of plain text and the associated ciphertext of several messages
Chosen Plain Text – chosen plain text is encrypted.  The attacker has the plaintext and ciphertext and can choose the plaintext that gets encrypted.
Adaptive Chosen Plain Text – selection of plain text is altered based on previous results
Ciphertext Only – only ciphertext is known.  The attacker has the ciphertext of several messages. Each of the messages has been encrypted using the same encryption algorithm.
Chosen Ciphertext – Portions of the cipher text are selected for trial decryption while having access to plain text.  The attacker can choose the ciphertext to be decrypted and has access to the resulting decrypted plaintext.
Adaptive Chosen Ciphertext - Chosen cipher text are selected for trial decryption where selection is based on previous results
Birthday Attack – the probability of two different messages having same message digest or finding two different messages that have the same message digest
Meet in the Middle – For attacking double encryption from each end and comparing in the middle
Man in the Middle – intercepting messages and forwarding on modified versions
Differential Cryptanalysis – Private key cryptography looking at text pairs after encryption looking for differences
Linear Cryptanalysis – using plain text and cipher text to generate a linear approximation of a portion of the key
Differential Linear Cryptanalysis – using both linear and differential approaches
Factoring – using mathematics to determine the prime factors of large numbers
Statistical – exploiting the lack of randomness in key generation

Public Key Certification Systems
n	A source could post a public key under the name of another individual
n	Digital certificates counter this attack, a certificate can bind individuals to their key
n	A Certificate Authority (CA) acts as a notary to bind the key to the person
n	CA must be cross-certified by another CA






Public Key Infrastructure - (PKI)
Integration of digital signatures and certificates.
n	Digital Certificates
n	Certificate Authorities (CA)
n	Registrations Authorities
n	Policies and procedures
n	Certificate Revocation
n	Non-repudiation support
n	Timestamping
n	Lightweight Directory Access Protocol
n	Security Enabled Applications
n	Cross Certification

Approaches to Escrowed Encryption
n	Allowing law enforcement to obtain the keys to view peoples encrypted data
n	Escrow the key in two pieces with two trusted escrow agents
n	Court order to get both pieces
n	Clipper Chip – implemented in tamper proof hardware

Key Escrow using Public Key Cryptography
n	Fair Cryptosystems – Sylvio Micali, MIT
n	Private key is split and distributed
n	Can verify each portion of the key without joining 

Key Management
n	Key control
n	Key recovery
n	Key storage
n	Key retirement/destruction
n	Key Change
n	Key Generation
n	Key theft
n	Frequency of key use

E-mail Security
n	Non-repudiation
n	Confidentiality of messages
n	Authentication of Source
n	Verification of delivery
n	Labeling of sensitive material
n	Control Access

Secure Multipurpose Internet Mail Extensions (S/MIME)
n	Adds secure services to messages in MIME format
n	Provides authentication through digital signatures
n	Follows Public Key Cryptography Standards (PKCS)
n	Uses X.509 Signatures

MIME Object Security Services (MOSS)
n	Provides flexibility by supporting different trust models
n	Uses MD5, RSA Public Key and DES
n	Permits identification outside of the X.509 Standard




Privacy Enhanced Mail (PEM)
n	Compliant with Public Key Cryptography Standards (PKCS)
n	Developed by consortium of Microsoft, Sun, and Novell
n	Triple DES-EDE – Symmetric Encryption
n	MD2 and MD5 Message Digest
n	RSA Public Key – signatures and key distribution
n	X.509 Certificates and formal CA

Pretty Good Privacy - PGP
n	Phil Zimmerman
n	Symmetric Cipher using IDEA
n	RSA is used for signatures and key distribution
n	No CA, uses “web of trust”
n	Users can certify each other

Message Authentication Code
n	Check value derived from message contents

SET – Secure Electronic Transaction
n	Visa and Mastercard developed in 1997
n	Encrypts the payment information
n	DES – Symmetric Encryption
n	RSA Public Key – signatures and key distribution

Secure Sockets Layer (SSL) - HTTPS
n	Developed by Netscape in 1994
n	Uses public key to authenticate server to the client
n	Also provides option client to sever authentication
n	Supports RSA public Key Algorithms, IDEA, DES, and 3DES
n	Supports MD5 Hashing
n	HTTPS header
n	Resides between the application and TCP layer
n	Can be used by telnet, FTP, HTTP and e-mail protocols.
n	Based on X.509

Transaction Layer Security
n	Successor to SSL

Internet Open Trading Protocol – (IOTP)
n	Aimed at consumer to business transaction
n	Flexible and future focused

MONDEX
n	Smart cash card application
n	Proprietary encryption algorithm
n	Card is same as cash

IPSec
n	Provides encryption, access control, and non-repudiation over IP.
n	Two Main Protocols are
n	Authentication Header – integrity, authentication and non-repudiation
n	Encapsulating Security Payload – encryption, limited authentication
n	Security Association is required between two parties – one way connection - Comprised of Security Parameter Index – (SPI) – 32 bit identifier
n	Bi-directional communication requires two Security Associations

n	In VPN implementation IPSec can operate in transport or tunnel mode
n	Tunnel mode – data and original IP header encrypted, new header is added 
n	Transport mode – data encrypted, header not
n	New header has address of VPN gateway
n	MD5 and SHA are used for integrity
n	Security Associations can be combined into bundles using either
n	Transport Adjacency
n	Iterated Tunneling
n	IKE – Internet Key Exchange is used for key management with IPSEC
n	IKE is set of three protocols:
n	Internet Security and Key Management Protocol (ISAKMP) –phases for establishing relationship 
n	Secure Key Exchange Mechanism – SKEME – secure exchange mechanism
n	Oakley – modes of operation needed to establish secure connection
S/WAN – Secure WAN – defines IPSec based widespread use of VPNs on the internet

S-HTTP – Alternative to SSL
n	Can be used to secure individual WWW Documents
n	SSL is session based

Secure Shell – SSH-2
n	Remote access via encrypted tunnel
n	Client to server authentication
n	Comprised of:
n	Transport Layer protocol
n	User Authentication protocol
n	Connection Protocol

Wireless Security
WAP – Wireless Application Protocol
Designed for mobile devices (PDA, Phones)
Set of protocols covering layers 7 to 3 of the OSI model
Less overhead than TCP/IP
n	Wireless Markup language (WML)
n	Wireless Application Environment (WAE)
n	Wireless Session Protocol (WSP)
n	Wireless Transport Security Protocol (WTLS)
n	Wireless Datagram Protocol (WDP)

For security WAP uses Wireless Transport Security Protocol (WTLS)
Three classes of security
n	Class 1 – Anonymous Authentication
n	Class 2- Sever Authentication
n	Class 3 – Two way client and server authentication

Security vulnerability of WAP
n	WAP GAP – where WTLS is decrypted and re-encrypted to SSL at the WAP gateway

C-HTML is competing with WML from Japan
C-HTML is stripped down HTML, C-HTML can be displayed on standard browser







IEEE – 802.11 Standards
n	Interface between clients and base station
n	802.11 Layers
n	The physical layer PHY can use:
n	DSSS -  Direct Sequence Spread Spectrum
n	FH – Frequency Hoping Spread Spectrum
n	IR – Infrared pulse modulation
n	MAC Layer – Medium Access Control
n	Specifies CSMA/CA Carrier Sense Multiple Access Collision Avoidance
n	Provides:
n	Data Transfer
n	Association
n	Re-association
n	Authentication - WEP
n	Privacy - WEP
n	Power Management


 
Domain 5 – Security Architecture and Models

Computer Architecture - Organization of the fundamental elements comprising the computer

Main components
n	CPU – Central Processing Unit
n	Memory
n	Input / Output devices

Arithmetic Logic Unit  - CPU contains ALU performs arithmetic and logical operations on binary

Computer elements connected via a group of conductors called the BUS
n	Address Bus
n	Data Bus
n	Control Bus

Memory

Cache Memory
n	Small amount of very high speed RAM
n	Holds instruction and data from primary memory that is likely to be used in the current operation, increases apparent RAM access time

Random Access Memory
n	Memory where locations can be directly addressed and the data that is stored can be altered.
n	RAM is volatile – lose power = lose data
n	DRAM – Dynamic RAM
n	data is stored in parasitic capacitance and needs to be refreshed – read and rewritten every few milliseconds
n	Multi-phase clock signals used
n	SRAM – Static RAM 
n	Uses latches to store the bits does not need refreshing
n	Single-phase clock signals used

Programmable Logic Device
n	Integrated circuit with connections or internal logic gates that can be changed through programming
n	Examples of PLD
n	ROM – Read Only Memory
n	PAL – Programmable Array Logic

ROM - Read Only Memory
n	Non-volatile storage where locations can be directly addressed
n	Data can not be altered dynamically
n	Data remains when power is lost
n	Some ROMs can not be altered
n	Other Flash type memories can be altered but slow data transfer compared to other types of memory
n	EPROMS – Erasable Programmable Read Only Memories
n	EEPROMS – Electrically Erasable Programmable Read Only Memories
n	Infrequent changes
n	AKA - firmware

Real or Primary Memory
n	Directly addressable by the CPU
n	Usually RAM


Secondary Memory
n	Non-volatile
n	Slower
n	Example Magnetic Disks

Sequential Memory
n	Must be searched from beginning
n	Example – Magnetic Tape Drive

Virtual Memory
n	Uses secondary memory in conjunction with primary memory to present the CPU with more virtual primary memory

Addressing Modules – CPU uses to address memory
n	Register Addressing – Addressing registers within the CPU or registers in the primary memory
n	Direct Addressing – Addressing a portion of primary memory with actual address of the memory
n	Absolute Addressing – addressing all of the primary memory space
n	Indexed Addressing – adding the memory address to and index register to then address memory location
n	Implied Addressing – Internal register no need to supply the address
n	Indirect Addressing – address specified in the instruction contains final desired location

Memory protection – means to prevent one program from modifying the memory contents of another.  Implemented by the Operating System or the Hardware.

Instruction Execution Cycle
Two Phases
n	Fetch
n	CPU presents address of the instruction to memory
n	Retrieves instructions located at that address
n	Execute
n	Instruction is decoded and executed
n	Controlled by the CPU clock signals
n	Multi-Phase clock signals used for DRAM
n	Single Phase clock signals used for SRAM
n	Some instructions require more than one machine cycle to execute
n	Different States of Operation:
n	Run or operating state
n	Application or problem state
n	Non-privileged instruction – subset of instructions for user
n	Supervisory State
n	Privileged instructions – System Administrator may execute
n	Wait State  - accessing slow memory

Modern Computer Enhancements

n	Pipelining – increases performance by overlapping the steps of instructions
n	Three Phases - Fetch – Decode – Execute
n	Complex Instruction Set – instructions perform many operations per instruction, based on taking advantage of longer fetch times
n	Reduced Instruction Set - simpler instruction that require less clock cycles to complete
n	Result of faster processors that enabled the fetch process to be done as quickly as decode and Execute
n	Scalar Processor – processor that executes one instruction at a time
n	Superscalar Processor – processor that enables concurrent execution of multiple instructions in the same pipeline
n	Very Long Instruction Word Processor – VLIW – processor in which a single instruction specifies more than one concurrent operation
n	Multiprogramming – Executes two or more programs simultaneously on a single processor
n	Multitasking – Executes two or more subprograms at the same time on a single processor
n	Multiprocessor – Executes two or more programs at the same time on multiple processors

Input / Output Structures
n	A processor communicates with outside devices through (I/O) interface adapters
n	Complex provide 
n	Data buffering
n	Timing and interrupt controls
n	Adapters have addresses on the computer bus
n	If the adapter has address in the memory space it is known on memory-mapped (I/O)
n	Benefit is that CPU sees adapter as any other memory device

Types of I/O: 
n	Block devices (write blocks of data; hard disk) 
n	Character devices (not addressable; keyboard and printer)

CPU operating states: ready state, problem state, supervisory state, and wait state

Direct Memory Access – DMA
Data is transferred directly to and from the memory bypassing the CPU

Interrupt Processing – an external signal interrupts the normal program flow and requests service, when the service is complete the CPU restores the state of the original program, CPU can turn off interrupts

n	Software – Binary codes is machine language instructions
n	Assembly Language - Mnemonics for basic instruction set specific to the computer
n	One to one relationship for each assembly instruction to each machine instruction
n	Source code - assembly goes through assembler to become object (machine) code
n	Disassembler will reverse machine code into assembly
n	MACRO’s can be used to represent several functions in assembly

n	High level languages – English like statements, C, Java, Pascal FORTAN, BASIC

n	High level code is compiled in compiler or interpreter into machine code
n	Compiler – FORTAN, C, Java
n	Interpreter – Java, BASIC

Generation Language (GL) 1GL (machine), 2GL (assembly), 3-5 GL (High level)
n	1 GL – machine language: Assembler – translates from assembly language to machine language.
n	2 GL – assembly language: Disassembler – translates machine language to assembly.
n	3 GL – Fortran, BASIC, C languages: Compiler – translates high-level language to machine code.
n	4 GL – NATURAL, FOCUS, and database query languages: Decompiler – translates machine language into high-level language.
n	5GL – Prolog, LISP and other Artificial Intelligence languages: Interpreter – translates high-level language one command at time to machine code.

Operating System (OS)– program or set of programs that controls the resources and operations of the computer

Controller - OS communicates with I/O through controller (i.e. disk controller)

Open systems – published specifications, subject to open review and evaluation, vulnerabilities exposed during review.

Closed systems – vendor proprietary usually not compatible with other systems, no open review, may have unexposed vulnerabilities

Distributed Computing
Migration from central computing to the client server model, including desktops.
Major concerns:
n	Desktops can contain sensitive information but are at risk
n	Users lack general security awareness
n	Desktop can provide an avenue of access into other critical systems
n	Modems can make the network vulnerable
n	Downloading data from the Internet increases risk of infection with malicious code
n	Desktop may not be physically secure
n	Lack of backups on desktop

Security Mechanisms
n	E-mail and download policies
n	Robust Access control, including biometrics at the desktop
n	GUI access to restrict access to critical information
n	File encryption
n	Separation of the processes that run in privileged mode
n	Protection of domains
n	Protection of sensitive disks with physical security
n	Distinct labeling according tom classification
n	Centralized backup of desktop files
n	Regular security awareness training
n	Control of software installed on desktops
n	Encryption and hash totals for use in sending information
n	Logging of transactions and transmissions
n	Application of other physical, logical and administrative access controls
n	DBMS systems that restrict access to data
n	Protection against environmental damage
n	Formal change management and development and implementations
n	Desktops included in DR and BCP plans

Protection Mechanisms
n	Protection Domain - Execution of memory space assigned to each process
n	Protects from unauthorized modification and executional interference

n	Trusted Computing Base – Total Combination of protection mechanisms
n	Hardware
n	Software
n	Firmware
n	Security perimeter - separates TCB from the rest of the system

n	Trusted Path -  must exist for user to gain protected access to the TCB

Protection Rings
n	Ring 0 - Most privileged domain is in the middle ring 0, usually the OS Kernel
n	Security Kernel - is hardware, firmware and software (TCB) that implements the Reference Monitor
n	Reference Monitor – a system component that enforces access control of an object
n	Reference Monitor Concept - an abstract machine that mediates all access of subjects to objects
n	Security Kernel must 
n	Mediate all access
n	Be protected from modification
n	Be verified as correct
n	Access rights decrease as rings increase, according to least privilege
n	Ring system implemented by MIT in MULTICS designed 64 rings, in practice 8 rings were used

Other Approaches
n	Using separate hardware
n	Using virtual machines on the same machine with different levels of security
n	Using a software security kernel that has its own hardware protection domain

Security Labels
n	Assigned to a resource to indicate classification level
n	Usually not changed
n	Effective access control mechanism
n	Require additional overhead for verification

Security Modes
Systems operate in different modes based on the level of classification and clearance of the users
n	High Mode of Operation – all users have a security clearance or authorization to access the information but not necessarily a need-to-know for all the information processed on the system (only some of the data). 
n	Multi Level Operation  - Permits two or more classification levels of information to be processed at the same time when all the users do not have the clearance of formal approval to access all the information being processed by the system
n	Dedicated – all users have the clearance or authorization and need-to-know to all data processed within the system.
n	Compartmented – all users have the clearance to access all the information processed by the system, but might not have the need-to-know and formal access approval.
n	Controlled – type of multilevel security limited level of trust in the systems hardware/software
n	Limited Access – minimum level of clearance is uncleared (no clearance) and sensitive but unclassified data

Additional Considerations
n	Covert Channel – Unintended communication path between two resources that allows transfer of information in violation of security policy
n	Lack of Parameter Checking – Failure to check the size of input streams, Can allow Buffer Overflow
n	Maintenance Hook – (trapdoor) allows maintenance of system bypassing security
n	Time of Check to Time of Use – attack that exploits the difference in time between time security applied and time that service is used

Recovery Procedures
n	Failure must not compromise the security of the system
n	If system restart is required it must re-start in safe mode (maintenance mode)
n	Maintenance Mode - allows access only by privileged users
n	Fault Tolerance – allows component of system to fail and recover
n	Fail Safe System – processing is halted if component of system fails
n	Fail Soft (resilient) – non critical processing is halted if component of system fails
n	Failover – switching to duplicate or “hot” backup
n	Cold Start – when the TCB and software may be inconsistent and outside intervention is required

Assurance
n	Degree of confidence in satisfaction of security needs

Evaluation Criteria
n	Trusted Computer Security Evaluation Criteria – (TCSEC) was developed in 1985 by National Computer Security Center (NCSC)
TCSEC Provides the following:
n	Basis for establishing security requirements in the acquisition specifications
n	Standard of security services that should be provided by the vendor
n	Means to measure trustworthiness of an information system
TCSEC is the Orange Book – part of rainbow series
n	Basic control objectives of Orange Book:
n	Security Policy
n	Assurance
n	Accountability

Orange Book Addresses:
n	Confidentiality
n	NOT Integrity
n	It looks specifically at the operating system and not other issues

Levels
D – Minimal Protection
C – Discretionary Protection – (C1 and C2)
B – Mandatory Protection – (B1, B2, and B3)
A – Verified protection, formal methods (A1)

Trusted Network Interpretation (TNI)– Red Book
n	Addresses confidentiality and integrity in trusted computer/communications network systems

Trusted Database Management System Interpretation – (TDI)
n	Addresses trusted database management systems

European Information Technology Security Evaluation Criteria (ITSEC)
n	Addresses confidentiality and integrity and availability
n	Target of Evaluation (TOE) – system to be evaluated
n	TOE must have a security target – including security enforcing mechanisms and security policy
n	Separately evaluates functionality and assurance
n	Ten Functionality Classes - F
n	Eight Assurance Levels - Q
n	Seven Levels of Correctness – E
n	Eight basic security functions
n	Listed as F-X, E

European ITSEC	TCSEC
F-C1, E1	C1
F-C2, E2	C2
F-B1, E3	B1
F-B2, E4	B2
F-B3, E5	B3
F-B3, E6	A1

Other Classes of ITSEC address high integrity and high availability

Common Criteria 
n	TCSEC, ITSEC and Canadian Trusted Computer Product Evaluation Criteria (CTCPEC) have evolved into one common criteria
n	Common Criteria defines Protection Profile that specifies the security requirements and protections of the product to be evaluated.
n	Organized around TCB entities
n	Physical and logical controls
n	Start up and recovery
n	Reference mediation
n	Privileged States

Certification and Accreditation
n	Formal methods to ensure that appropriate safeguards are in place and functioning per the specifications
n	Must be regularly checked after a defined period of time

Certification – evaluation of technical and non-technical security features to establish how the design meets the security requirements

Accreditation – A formal declaration by a Designated Approving Authority (DAA) where a system is approved to operate in a security mode


US Defense and Government Accreditation and Certification Standards
DITSCAP – Defense Information Technology Security Certification Accreditation Process
NIACAP - National Information Assurance Certification Accreditation Process

DITSCAP – Defense Information Technology Security Certification Accreditation Process
Establishes a standard process, a set activities, general task descriptions and a management structure to certify and accredit system will maintain its required security posture.
Four Phases of DITSCAP 
n	Definition – understanding of environment and architecture
n	Verification – Verify compliance with System Security Authorization (While evolving)
n	Validation - Validate compliance with System Security Authorization (final)
n	Post Accreditation – continuing operation

NIACAP - National Information Assurance Certification Accreditation Process
n	Minimum national standards for accrediting national security system
n	Establishes a standard process, a set activities, general task descriptions and a management structure to certify and accredit system will maintain its required security posture.
Three types of NIACAP accreditation
n	Site accreditation – evaluates application at self contained location
n	Type accreditation – evaluates application at number of locations
n	System accreditation - evaluates a major application or support system

Information Security Models
n	Access control models
n	Integrity Models
n	Information Flow Models

Access Control Models
Access Matrix
Take-Grant
Bell-Lapadula Confidentiality
State Machine

Access Matrix
Straight Forward provides access rights to subjects for objects.
n	Access Rights – Read, write and execute
n	Subject – can be a person or a program
n	Objects – file or storage device
n	Columns - are called Access Control Lists
n	Rows - are capability lists
n	Supports Discretionary Access Control
n	Triple - Subjects capability is defined by a triple (object, rights, random#)
n	The random number prevents spoofing

Take-Grant Model
Uses a directed graph to specify the rights a subject can transfer to an object or take from another subject.

Bell-Lapadula – confidentiality model
n	Developed to formalize the US Department of Defense multilevel security policy
n	Only deals with confidentiality does not deal with integrity or availability
n	Based on Government Classification – Unclassified, Sensitive But Unclassified (SBU), Confidential, Secret, Top Secret
n	Must have need to know
n	A Trusted Subject can violate the *property 
n	Does not address client/server model
n	Based on State Machine Concept
n	Starts at secure state and transitions from one state to another.  
n	The initial state must be secure and the transitions result in a secure state
Bell-Lapadula Security State Defined by three properties:
1.	Simple Security Property (ss Property) – no reading from lower subject to higher object (No Read Up)
2.	The * (star) security Property – No writing from higher subject to lower object (No write Down)
n	Trusted Subject can violate the star property but not its intent
n	Strong * property – no reading or writing to another level
3.	Discretionary Security Property – Uses Access Matrix to specify discretionary access control

Discretionary access can be:
n	Content Dependent – access decisions based on data contained in the object data.
n	Context Dependent – access based on subject or object attributes to make these decisions (i.e. job role, earlier accesses, and file creation dates and times).

Weaknesses of Bell-Lapadula
n	Does not address covert channels
n	Does not address modern systems that use file sharing and server
n	Does not define secure state transition
n	Based on multilevel security does not address other policy types

Integrity Models

Biba Integrity Model
Integrity defined by three goals
n	Data protected from modification by unauthorized users
n	Data protected from unauthorized modification by authorized users
n	Data is internally and externally consistent.

Biba Integrity Model 
n	Developed in 1977 as an integrity add on to Bell-Lapadula
n	Lattice Based uses less than or equal to relation
n	A lattice structure is a set with a least upper bound (LUB) and a greatest lower bound (GLB)
n	Lattice represents a set of integrity classes (IC) and an ordered relationship
n	Lattice = (IC,  , LUB, GUB)

Integrity Axioms
1	The Simple Integrity Axiom - no reading of lower object from higher subject (No Read Down)
2	The * (star) Integrity Axiom – No writing from lower subject to higher object (No write Up)
3	A subject at a lower level of integrity can not invoke a subject at a higher level of integrity

Clark-Wilson Integrity Model
n	Two elements: well formed transaction and separation of duties.
n	Developed in 1987 for use in real-world commercial environment
n	Addresses the three integrity goals
n	Constrained Data Item (CDI) – A data Item whose integrity is to be preserved
n	Integrity Verification Procedure (IVP) – confirms that all CDIs have integrity
n	Transformation Procedure (TP) – transforms a CDI from one integrity state to another integrity state
n	Unconstrained Data Item – data items outside of the control area of the modeled environment
n	Requires Integrity Labels

Information Flow Models
n	Each object and subject is assigned security class and value; info is constrained to flow in directions that are permitted by the security policy.
n	Based on state machine and consists of objects, state transitions and lattice (flow policy) states.
n	Object can be a user
n	Each object is assigned a security class and value
n	Information is constrained to flow in the directions permitted by the policy

Non-interference Model
Actions of group A using commands C are not seen by users in Group B using commands D

Composition Theories
When smaller systems are combined they must maintain the component system security properties

McClean – defined internal and external compositional constructions
n	External Constructs
n	Cascading – one systems input is the output of another
n	Feedback – one systems output is input to another system and returned as input to the first system
n	Hookup – a system that communicates with another system and external entities
n	Internal Constructs:
n	Intersection, Union and Difference
Conclusion – security maintained in cascading constructs but subject to other system variables for other constructs

Orange Book – Trusted Computer Security Evaluation Criteria
n	(TCSEC) was developed in 1985 by National Computer Security Center (NCSC)

n	D – Minimal protection
n	Evaluated but fail to meet requirements

n	C – Discretionary Access Control
n	C1 – Discretionary Security Protection
n	Nominally satisfies discretionary controls
n	C2 – Controlled Access protection
n	Users accountability - through login and auditing

n	B – Mandatory Access Control
n	B1 – Labeled Security
n	Data labeling
n	Informal security policy model
n	B2 – Structured
n	Trusted Facility Management - Support Operator and Security Administrator
n	Covert Channel – Covert Storage Channels
n	Configuration Change Management – Development and Maintenance
n	B3- Security Domains
n	Trusted Facility Management – Identify Security Administrator Functions
n	Covert Channel – Covert Storage and Covert Timing Channels
n	Trusted Recovery Required
n	Configuration Change Management – Development and Maintenance

n	A – Verified Design
n	A1 – Verified Design
n	Trusted Facility Management – Identify Security Administrator Functions
n	Covert Channel – Covert Storage and Covert Timing Channels
n	Trusted Recovery Required
n	Configuration Change Management – Entire System Lifecycle


European ITSEC	TCSEC	Common Criteria
E0	D	EAL1
F-C1, E1	C1	EAL2
F-C2, E2	C2	EAL3
F-B1, E3	B1	EAL4
F-B2, E4	B2	EAL5
F-B3, E5	B3	EAL6
F-B3, E6	A1	EAL7
 
Domain 6 – Operations Security

Triples
n	Threat – an event that could cause harm by violating the security ( i.e. Operator abuse of privileges)
n	Vulnerability – weakness in a system that enables security to be violated (i.e. Weak Segregation of duties)
n	Asset – anything that is a computer resource (i.e. software data)

C.I.A.
n	Confidentiality – operations controls affect confidentiality of data.
n	Integrity – how well operations controls are implemented affects data integrity
n	Availability – fault tolerance and ability to recover

Controls and protections
Controls to protect hardware, software and media from:
n	Threats in an operating environment
n	Internal and external intruders
n	Operators inappropriately accessing resources

Categories of Controls
n	Preventative – prevent harmful occurrence
n	Lower amount and impact of errors entering the system
n	Prevent unauthorized intruders from accessing the system
n	Detective – detect after harmful occurrence
n	Track unauthorized transactions
n	Corrective – restore after harmful occurrence
n	Data recovery

Additional Control Categories
n	Deterrent Control – encourage compliance with external controls
n	Application Controls – designed into software applications
n	Transaction Controls – control over the various stages of a transaction
n	Input Controls – ensure transactions properly input
n	Processing Controls – guarantee transactions are proper and valid
n	Output Controls – protect the confidentiality and integrity of output
n	Change Controls – preserve integrity when configuration changes are made
n	Test Controls – ensure data integrity and confidentiality of data during testing

Orange Book Controls – TCSEC – Trusted Computer Security Evaluation Criteria
Assurance – level of confidence that security policies have been implemented correctly

Operational Assurance – focuses on basic features and architecture of a system
n	System Architecture
n	System Integrity
n	Covert Channel Analysis
n	Trusted Facility Management
n	Trusted Recovery

Life Cycle Assurance – controls and standards required for building and maintaining a system
n	Security Testing
n	Design Specification and testing
n	Configuration Management
n	Trusted Distribution



Covert Channel Analysis
n	An information path that is not normally within a system and is therefore not protected by the systems’ normal security mechanism.
n	Secret ways to convey information to another program or person
n	Covert Storage Channels  - convey information by changing stored data (B2)

n	Covert Timing Channels – convey information by altering the performance of or modifying the timing of system resources in measurable way. (B3, A1= Storage and Timing)

Combat Covert Channel Analysis - with noise and traffic generation

Trusted Facility Management  - Required for B2, B3, and A1
n	Defined as assignment of a specific individual to administer the security of a system.  (Security Administrator)

Separation of Duties 
n	Assign different tasks to different personnel
n	No single person can completely compromise a system
n	Related to the concept of least privileges – least privileges required to do one’s job

n	Secure Systems - System Administrator and Security Administrator must be different roles.
n	Highly Secure Systems - System Administrator, Security Administrator, and Enhanced Operator must be different roles.
n	If same person roles must be controlled and audited.

System Admin – Enhanced Operator Functions
n	Installing software
n	Start up and shut down of system
n	Adding removing users
n	Performing back up and recovery
n	Handling printers and queues

Security Administrator Functions
n	Setting user clearances, initial passwords and other security characteristics for new users
n	Changing security profiles for users
n	Setting file sensitivity labels
n	Setting security of devices
n	Renewing audit data

n	B2 security level requires that systems must support separate operator and system administrator roles. 
n	B3 and A1, systems must clearly identify the functions of the security administrator to perform the security-related functions.

Rotation of duties
Limiting the length of time a person performs duties before being moved

Trusted Recovery - Required for B3 and A1 levels
n	Ensures Security is not breached when a system crashes or fails
n	System must be restarted without compromising security
n	Two primary activities
n	Failure Preparation – 
n	Backups on a regular basis
n	System Recovery - 
n	Rebooting in single user mode – no other users allowed on the system
n	Recovering all file systems
n	Restoring files
n	Recovering security
n	Checking security critical files


Three hierarchical recovery types:
n	Manual Recovery – Sys Admin must be involved
n	Automated Recovery – no intervention for single failure
n	Automated Recovery without Undue Loss – similar to Automated Recovery, higher level pf recovery no undue loss of protected object

Configuration Change Management – Required B2, B3 and A1
n	Process of tracking and approving changes
n	Identify, control and audit changes
n	Changes to the system must not diminish security
n	Includes roll back procedures
n	Documentation updates to reflect changes
n	Recommended for systems below the required B2, B3 and A1
n	Change Control Functions:
n	Orderly manner and formalized testing
n	Users informed of changes
n	Analyze effects of changes
n	Reduce negative impact of changes
n	Configuration Management required for Development and Implementation stages for B2 and B3
n	Configuration Management required for life cycle of system for A1

Administrative Controls
n	HR and personnel controls
n	Personnel Security – 
n	Employment screening
n	Mandatory Vacation
n	Warnings and Termination for violating security policy
n	Separation of Duties
n	Least Privileges
n	Need to Know
n	Change Control/ Configuration Control
n	Record Retention and Documentation

Least privilege
n	No access beyond job requirements
n	Group level privileges for Operators
n	Read Only
n	Read /Write - usually copies of original data
n	Access Change – make changes to original data

Operations Jobs
n	Computer Operator – backups, system console, mounting tapes, hardware, software
n	Operations Analyst – works with application developers, maintenance programmers and computer operators
n	Job Control Analyst – responsible for overall job control quality
n	Production Scheduler – planning and timing of processing
n	Production Control Analyst – printing and distribution of reports
n	Tape Librarian – collects tapes, manages off-site storage

Record Retention - Records should be maintained according to management, legal, audit and tax requirements

Data Remanence – Data left on media after it has been erased

Due care and Due Diligence – Security Awareness, Signed Acceptance of Employee Computer Use Policy

Documentation – procedures for operations, contingency plans, security polices and procedures

Operation Controls

Resource Protection
n	Protecting Resources from disclosure alteration or misuse
n	Hardware – routers, firewalls, computers, printers
n	Software – libraries, vendor software, OS software
n	Data Resource – backup data, user data, logs

Hardware Controls 
n	Hardware Maintenance
n	Requires physical and logical access by support and vendors
n	Supervision of vendors and maintenance, background checks
n	Maintenance Accounts
n	Disable maintenance accounts when not needed
n	Rename default passwords
n	Diagnostic Port Control
n	Specific ports for maintenance
n	Should be blocked from external access
n	Hardware Physical Controls – require locks and alarms
n	Sensitive operator terminals
n	Media storage rooms
n	Server and communications equipment
n	Modem pools and circuit rooms

Software Controls
n	Anti-virus Management – prevent download of viruses
n	Software Testing – formal rigid software testing process
n	Software Utilities – control of powerful utilities
n	Safe software Storage – prevent modification of software and copies of backups
n	Back up Controls – test and restore backups

Privileged Entity Controls –“ privileged operations functions”
n	Extended special access to system commands
n	Access to special parameters
n	Access to system control program – some only run in particular state

Media Resource Protection

Media Security Controls – prevent the loss of sensitive information when the media is stored outside the system
n	Logging – log the use of the media, provides accountability
n	Access Control – physical access control
n	Proper Disposal – sanitization of data – rewriting, degaussing, destruction

Media Viability Controls – protect during handling, shipping and storage
n	Marking – label and mark media, bar codes
n	Handling – physical protection of data
n	Storage – security and environmental protection from heat, humidity, liquids, dust, smoke, magnetism


Physical Protection
Protection from physical access
n	Hardware – routers, firewalls, computers, printers
n	Software – libraries, vendor software, OS software

Physical piggybacking – following an authorized person through a door

Monitoring and Auditing
Monitoring – problem identification and resolution
Monitor for:
n	Illegal Software Installation
n	Hardware Faults
n	Error States
n	Operational Events
 
Penetration Testing – Testing a networks defenses by using the same techniques as external intruders
n	Scanning and Probing – port scanners
n	Demon Dialing – war dialing for modems
n	Sniffing – capture data packets
n	Dumpster Diving – searching paper disposal areas
n	Social Engineering – most common, get information by asking

Violation Analysis
n	Clipping levels must be established to be effective
n	Clipping Level – baseline of normal activity, used to ignore normal user errors
n	Profile Based Anomaly Detection
n	Looking for:
n	Repetitive Mistakes
n	Individuals who exceed authority
n	Too many people with unrestricted access
n	Patterns indication serious intrusion attempts

Auditing
IT Auditors Audit:
n	Backup Controls
n	System and Transaction Controls
n	Data Library Controls
n	Systems Development Standards
n	Data Center Security
n	Contingency Plans

Audit Trails
n	Enables tracking of history of modifications, deletions, additions.
n	Allow for accountability
n	Audit logs should record:
n	Transaction time and date
n	Who processed transaction
n	Which terminal was used
n	Various security events relating to transaction

Also should look at:
n	Amendment to production jobs
n	Production job reruns
n	Computer Operator practices


Other issues with audit logs:
Retention and Protection of audit media and reports
Protection against alteration

Problem Management
Goals of problem management:
n	Reduce failures to a manageable level
n	Prevent occurrence of a problem
n	Mitigate the impact of problems

Potential Problems:
n	Performance and availability of computing resources
n	The system and networking infrastructure
n	Procedures and transactions
n	Safety and security of personnel

Abnormal Events - that can be discovered by an audit
n	Degraded resource availability
n	Deviations from the standard transaction procedures
n	Unexplained occurrences in a processing chain

Objective of problem management is resolution of the problem

Threats and Vulnerabilities
Threat - if realized can cause damage to a system or create a loss of C.I.A.
Vulnerability – a weakness in a system that can be exploited by a threat

Threats:
Accidental loss
Operator input error and omissions - manual input errors
Transaction processing errors – programming errors

Inappropriate Activities:
n	Can be grounds for job action or dismissal
n	Inappropriate content – storing inappropriate content like porn
n	Waste of Corporate Resources – personal use of hardware and software
n	Sexual or Racial Harassment – Using e-mail or other resources to distribute inappropriate material
n	Abuse of privileges or rights – using unauthorized access levels to violate confidentiality of company data

Illegal Computer Operations
n	Eavesdropping –  sniffing, dumpster diving, social engineering
n	Fraud – collusion, falsified transactions
n	Theft – information or trade secrets, physical hardware and software theft
n	Sabotage – Denial of Service (DoS), production delays
n	External Attacks – malicious cracking, scanning, war dialing

Vulnerabilities
n	Traffic/Trend Analysis – analyzing data characteristics
n	Countermeasures include:
n	Padding Messages – making messages uniform size
n	Sending Noise – transmitting non-informational data elements to disguise real data
n	Covert Channel Analysis – unintended channel


Data Scavenging
n	Piecing together information from bits of data
n	Keyboard Attacks – sitting at the keyboard using normal utilities to gain information
n	Laboratory Attack – using very precise electronic equipment

IPL Vulnerabilities – Initial Program Load
n	Ability to put the system in single user mode at boot up
n	Grants Operator powerful features

Network Address Hijacking
n	Enables intruder to capture traffic for analysis or password theft
n	Intruder can reroute the data output, obtain supervisory terminal function and bypass system logs.




 





 
Domain 7 – Applications and System Development

Software Development Lifecycle
n	Goals:
n	Produce Quality product that meets users needs
n	Stay within budget and time schedule

Simplistic Model
Took into account each stage but did not take into account any rework that may be required by later stages

Waterfall Model
n	Allows developer to go back and work on the previous stage
n	Limited to one stage back
n	Fundamental problem:
n	Assumes that a stage will finish at a specific time
n	Usually not the case in the real world
n	If an ending phase is forcibly tied to a milestone, the milestone can not be considered met until the rework is concluded
n	In 1976 Barry Boehm, reworked waterfall model to have all phases end with a Milestone and the back references represents verification and validation against baselines

Verification – evaluates the product against the specification

Validation – evaluates the product against the real world requirements

Waterfall Model:  System RequirementsSoftware RequirementsAnalysisProgram DesignCodingTestingOperations & Maintenance

The Spiral Model
n	Developed in 1988 by Barry Boehm
n	Incorporates the various phases of software development
n	Broken out into Quadrants
n	Cost is on the radial dimension (Y – Axis)
n	Quadrants:
n	Lower Left – Developing Plans
n	Upper Left – Defines Objectives
n	Upper Right – Prototyping to identify risks
n	Lower Right – Final Development
n	Left Horizontal Axis represents major review to complete each full cycle

Information Security and the Life Cycle Model
n	Information Security: controls conception, development, implementation, testing, and maintenance should be conducted concurrently with the system software life cycle phases

Testing Issues
n	Unit testing should be addressed when modules are designed
n	Personnel separate from the developers should test
n	Should include out of range situations
n	Test cases should be used with known expected values

Software Maintenance Phase
n	Request Control – manage user requests
n	Establish priorities
n	Estimate Costs
n	Determine interface presented to user

Change Control 
n	Recreating and analyzing the problem
n	Developing changes and tests
n	Performing quality control
n	Tools to be used for changes
n	Documentation of changes
n	Restriction of changes’ effect on other parts of code
n	Recertification and accreditation

n	Release Control
n	Issuing the latest release of the software

Configuration Management
BS 7799 – The discipline of identifying components of a continually evolving system for the purposes of controlling changes to those components maintaining integrity and traceability throughout the lifecycle.

n	Configuration Item – component which is to be changed
n	Version – recorded state of the configuration item
n	Configuration – collection of component configuration
n	Building – process of assembling a version
n	Build List – set of version used to build configuration item
n	Software Library – controlled area

Configuration Identification – identify and document the functional characteristics of configuration item

Configuration Control – control changes to configuration items from software library, issuing versions

Configuration Status Accounting – record the processing of changes

Configuration Audit - Control of the quality of configuration management

The Software Capability Maturity Model
n	Quality of finished product is a component of the quality of the development process
n	CMM developed by the Software Engineering Group (SEI) in 1986
n	Defines Five Maturity Levels
n	Level 1 – Initiating – competent people, processes are informal and ad hoc
n	Level 2 – Repeatable – has project management processes
n	Level 3 – Defined – technical practices are integrated with management practices
n	Level 4 – Managed – product and processes are quantitatively controlled
n	Level 5 – Optimizing – Continuous process improvement

 The Software CMM supports the concept of continuous improvement

Process Improvement IDEAL Model
Phase 1 – Initiate – begin formal process improvement effort
Phase 2 – Diagnose – Perform Assessment
Phase 3 – Establish – Develop prioritized action plan
Phase 4 – Action – implement process improvement
Phase 5 – Leverage – reassess and continuously improve

Benefits:
n	Improved Software Quality
n	Reduced Lifecycle
n	More accurate scheduling
n	Management visibility
n	Proactive Planning and tracking

Software Development Life Cycle:
1. System Feasibility
Information Security Policy	Legal Issues
Standards	Early Validation of concepts

2. Software Plans & Requirements
Threats	Legal Liabilities
Vulnerabilities	Cost/Benefit Analysis
Security Requirements	Level of Protection Desired
Reasonable Care	Develop Test Plans
Due Diligence	Validation

3. Product Design
Incorporate Security Specifications	Design Documentation
Adjust Test Plans and Data	Evaluate Encryption Options
Determine Access Controls	Verification

4. Detailed Design
Design Security Controls Commensurate with legal requirements	Detailed Documentation Design
Design Access Controls	Consider Business Continuity Issues
Employ Encryption	Finalize User GUI
Adapt Security Test Plans	Verification

5. Coding
Develop information security-related code	Support business continuity plan
Implement unit testing	Develop documentation
Incorporate other modules or units	

6. Integration Product
Integrate Security Components	Refine Documentation
Test Integrated Modules	Conduct Security Related product verification

7.Implementation
Install Security Software	Test Security Software
Run Systems	Complete Documentation, certification, and accreditation
Conduct Acceptance Testing	

8. Operations & Maintenance
Revalidate Security controls	Deliver changes
Conduct Penetration testing and vulnerability analysis	Evaluate conformance to SLA and validations
Manage Request for Changes	Update documentation, recertification
Implement change control	


Object Oriented Systems
n	Group of independent objects, cooperate to provide system’s functionality
n	Objects are encapsulated – can be viewed as a black box
n	According to Booch, each object has a State, Behaviour, and Identity

Fundamentals of Object Oriented Systems
n	Message – communication to an object to carry out an operation
n	Method – the code that defines the action of the object in response to a message
n	Behavior – results exhibited by an object in response to a message
n	Class – collection of common objects
n	Instance – objects are instances of classes that contain their methods
n	Inheritance – method and class are inherited by a subclass
n	Delegation – forwarding a request by an object to another object, no method to service the request itself
n	Polymorphism – is objects of many different classes that are related by some common superclass; thus any object denoted by this name is able to respond to some common set of operations in a different way
n	Polyinstantiation – is the development of a new version of an object from another object replacing variables with other values.
n	For example, relational database, the name of a military unit may be classified in the database and may have an ID # as the primary key. If another user at a lower classification level attempts to create a confidential entry for another unit using the same id# as a primary key, a rejection of the attempt would infer to the lower level user the same ID exists at a higher classification.
n	To avoid inference, systems will allow same id# for lower class and the DBMS would manage to permit same primary key for two different units
n	Prevents inference violations

Phases of development for object orientation:
n	Object Oriented Requirements Analysis (OORA) – defines classes of objects and interaction
n	Object Oriented Analysis (OOA) – understanding and modeling a problem
n	Domain Analysis (DA) – identify objects and classes common to all application
n	Object Oriented Design (OOD) – object is the basic unit of modularity
n	Object Oriented Programming (OOP) – emphasizes employment of objects in programming

Reusing tested objects reduces time and testing for development

Object Request Brokers: 
n	Objects made available to users across networks. 
n	ORBs are middleware because they reside between two other entities 
n	Establishes client/server relationship between objects

Common Object Request Broker (CORBA) Architecture:
n	Developed by Object Management Group (OMG)
n	Defines industry standard enabling different programs on different platforms to communicate

Common Object Model (COM)
n	Formerly known as Object Linking and Embedding (OLE)
n	Support exchange of objects between programs

Distributed Common Object Model (DCOM)
Support exchange of objects across networks

Object Oriented Languages:
n	Simula 67 – first Object Oriented Language
n	C++
n	Smalltalk

Artificial Intelligence Systems
Using software and hardware to solve problems
Two Types of AI: (Expert Systems, and Neural Networks)
Expert Systems – exhibits reasoning similar to that of a human
n	Builds knowledge base (in the form of If-Then statements) of the domain to be addressed in the form of rules and an inference mechanism to determine if the rules have been satisfied by system input 
n	Expert System = Inference engine + knowledge base
n	Knowledge Base - contains facts and rules
n	Inference Engine – compares information acquired to the knowledge base
n	If there is a match the rule “fires”
n	Certain rules have a higher priority – Salience

Expert Systems Operate in two modes:
Forward Chaining – acquires information and comes to a conclusion
Backward Chaining – backtracks to determine if a hypothesis is correct

Uncertainty
Bayesian Theory or “fuzzy logic”

Fuzzy Logic (addresses uncertainties)
n	Degrees of uncertainty whether something is true or false
n	Fuzzification – apply membership function to input variable to determine degree of truth
n	Inference – truth value applied to conclusion of each rule
n	Composition – all subsets combined
n	Defuzzification – convert fuzzy subset to a number

Spiral Model
n	Can be used to build expert system
n	Acquisition of Knowledge is key
n	Is a meta-model that incorporates a number of the software development models.
n	Stages
n	Analysis
n	Specification
n	Development
n	Deployment
n	Verification and validation – concerned with inconsistencies and conflicting rules

Neural Networks – based on functioning of biological neurons
n	Neurons, signals are exchanged among neurons through electrical pulses traveling along an axon 
n	Electrical pulse arrives at a neuron at points called synapses 
n	Output = Input1*Weight1 + Input2*Weight2 
n	Summation of inputs with dynamic weights assigned to them
n	One summing node is called a single-layer network
n	Multiple summing nodes is a multi-layer network
n	Training develops the weights
n	Neural networks can be trained to give the correct response for each input.

Database Systems
Can be used to define, store and manipulate data without writing specific programs to perform these functions.

Different Types of Databases
n	Hierarchical
n	Mesh
n	Object-Oriented
n	Relational
 
Database Security Issues
n	Security is provided in relational databases through views.
n	Virtual relation that combines information from other relations.
n	The DBMS can be compromised by circumventing the normal security controls.
n	Aggregation – Act of obtaining information of higher sensitivity by combining information from lower levels of sensitivity.
n	Inference – is ability of users to infer or deduce info about data at sensitivity levels for which they do not have access.  A link that enables an inference to occur is called an inference channel.
n	Open Database Connectivity (ODBC) – developed by Microsoft must be controlled.

Data Warehouse and Data Mining
Data Warehouse – repository of information from heterogeneous databases that is available for users to make queries.
n	Data is normalized and redundant data is removed.
n	Data warehouse and mining can be applied to audit logs and other info to find system anomalies.

n	Data mining:  Objective is to find relationships that were unknown up until now among data in warehouse. Searching for correlations
n	Metadata:  Correlations or data about data 
n	Data mart: Metadata is not stored in data warehouse.  Metadata usually stored in a separate system.

Data Dictionary 
n	Database system for developers
n	Records all data structures used by an application

Application Controls

Application Control Type	Accuracy	Security	Consistency
Preventative	Data Checks, custom screens, validity checks, contingency planning and backups	Firewalls, reference monitors, sensitivity labels, traffic padding, encryption, data classification, one-time passwords, separate test and development environments	Data Dictionary, programming standards, DBMS
Detective	Cyclic redundancy checks, structured walk throughs, hash totals, reasonableness checks	IDS, and audit trails	Comparison tools, relationship tests, reconciliation controls
Corrective	Backups, control reports, before and after imaging reports, checkpoint restarts	Emergency response, and reference monitor	Programs comments, database controls


Service Level Agreements
n	Guarantees the level and quality of service
n	Metrics in SLAs
n	Turn around times
n	Average response times
n	Number of on-line users
n	System utilization rates
n	System up times
n	Volume of transactions
n	Production problems

Distributed Systems
n	Pose special challenges to security
n	Security for distributed systems should include:
n	Access control
n	Identification
n	Authentication
n	Intrusion detection
n	Emergency response
n	Logs
n	Audit trails

n	Client/Server – is a type of distributed system
n	Agent – surrogate program performs services on behalf of another
n	Proxy – acts on behalf of principal but may hide the principal
n	Applets – small applications in Java or C++, mobile code
n	Applets can be downloaded from the web into a web browser.  Applet can execute in the network browser
n	Java 
n	Designed to run on constrained space
n	Java is an object-oriented, distributed, interpreted (not compiled), architecture-neutral, multithreaded, general purpose programming language
n	Thread – lightweight process
n	Interpreted language executes one line at a time, run-time biding
n	Compiled language is translated into machine code, binding at compile time
n	Active X – can download mobile code in BASIC and C++
n	Establishes trust between client and server with digital certificates

Malicious Mobile Code Defenses
Ie : Java and ActiveX code downloaded into a Web browser from the WWW.
n	Configure firewall to screen applets
n	Configure Web Browser to restrict or prevent applets
n	Configure Web Browser to restrict or prevent applets from trusted servers
n	Provide user awareness training on mobile code threats

Centralized Architecture
Centralized is easier to protect than distributed.

Real Time Systems
n	Operate by acquiring data from sensors and transducers in real time and make real time decisions
n	Example: “Fly by wire” control of supersonic aircraft
n	Availability is crucial
n	Addressed through RAID – disk mirroring
n	Fault Tolerant Systems – has to detect and take action to recover from faults

Others:
n	Black-box testing observes the system external behavior.
n	White-box testing is a detailed exam of a logical path, checking the possible conditions. 
n	Compiled code poses more risk than interpreted code because malicious code can be embedded in the compiled code and can be difficult to detect.
n	Regression testing is the verification that what is being installed does not affect any portion of the application system already installed. It generally requires the support of automated process to repeat tests previously undertaken. 
n	Code comparison is normally used to identify the parts of the source code that have changed. 
n	Integration testing is aimed at finding bugs in the relationship and interfaces between pairs of components. It does not normally test all functions. 
n	Unit testing is the testing of a piece of code. It will only detect errors in the piece of code being tested.  

Domain 8 – Business Continuity and Disaster Recovery Planning

Making the plans for recovery and putting them into action to recover with as little impact on the business as possible.

Business Continuity – ensuring the business can continue in an emergency
Disaster Recovery – recover as quickly as possible

BCP Process includes:
n	Scope and Plan Initiation
n	Business Impact Analysis (BIA)
n	Business Continuity Plan development

DRP Process includes:
n	DRP planning process
n	Testing the DRP
n	Disaster Recovery Procedures

Key difference between BCP and DRP - DRP addresses the procedures to be followed during and after the loss

Business Continuity Planning
n	Created to prevent interruptions to normal business activity
n	Protect critical business process from man made and natural disasters
n	Minimize the effect and all resumption of business process

BCP Should Address:
n	Local and Wide Area Networks and servers
n	Telecommunications and data links
n	Workstations and workspaces
n	Applications software and data
n	Media and records storage
n	Staff duties

Number One priority is always People First!

Continuity Disruptive Events
Natural Events:
n	Fires, Explosions, hazardous material spills of environmental toxins
n	Earthquakes, storms, floods, and fires from nature
n	Power outages and utility failures

Man Made Events:
n	Bombings Sabotage
n	Strikes, job actions
n	Employee or Operator unavailability due to emergency evacuation
n	Communications infrastructure failures

Four Prime Elements of BCP
n	Scope and Plan Initiation – marks the beginning of BCP process
n	Business Impact Analysis – used to help business understand the impact of a disruptive event
n	Business Continuity Plan Development – using information from the BIA to develop the actual BCP Plan, includes testing
n	Plan Approval and Implementation – This involves getting final management approval, creating awareness, updating as needed

Scope and Plan Initiation –
n	Creating the scope
n	Creating detailed account of work required
n	Listing the resources to be used
n	Defining management practices

Roles and Responsibilities
n	BCP is enterprise wide, requires involvement from many personnel enterprise wide

BCP Committee – Responsible to create, implement and test the plan
n	Made up of
n	Senior Management
n	Business Units
n	Information Systems
n	Security Administrator

Senior Managements Role
n	Has ultimate responsibility for all phases of the plan
n	Senior Management support is critical

Due Diligence - Stock Holders may hold Senior Management responsible as well as the Board of Directors if a disruptive event causes losses that could have been prevented with base standards of care

BCP Involvement
Who	Does What
Executive Management	Initiates project, gives final approval, gives ongoing support
Senior Business Unit Management	Identifies and prioritizes time critical systems
BCP Committee	Directs the planning, implementation and test processes
Functional Business Units	Participate in implementation and testing

Business Impact Assessment
n	Helps to document what impact a disruptive event will have on the business

Vulnerability Assessment
n	Three Elements:
n	Criticality Prioritization – every business unit process is identified and prioritized
n	Downtime Estimation – Determine Maximum Tolerable Downtime (MTD), often much shorter than expected
n	Resource Requirements – resource requirements for critical processes

Business Impact Analysis
n	Four Steps
n	Gathering assessment material
n	Perform the assessment
n	Analyze the compiled information
n	Document the results

Gathering assessment material
n	Org Chart to determine functional relationships
n	Examine Business Success Factors, priorities and alternate processing

The Vulnerability Assessment
n	Often part of the BIA, similar to risk assessment, smaller than full risk assessment
n	Both quantitative and qualitative approaches
n	Conduct a loss impact analysis.
n	Necessary to define loss criteria quantitatively and qualitatively

Quantitative Loss Criteria
n	Incurring financial loss from loss of revenue or capital expenditure
n	Additional operational expenses incurred due to disruptive event
n	Incurring financial loss from resolution of violated contract
n	Incurring financial loss from regulatory compliance

Qualitative Loss Criteria
n	Loss of competitive edge
n	Loss of public confidence
n	Incurring public embarrassment

Critical Support Areas must be defined:
n	Telecommunications, data communications, Information Technology Areas
n	Physical Infrastructure or plant facilities, transportation
n	Accounting, Payroll, transaction processing, customer service, purchasing

Analyze The Compiled Information
n	Documenting the process
n	Identify Interdependencies
n	Determine acceptable interruption period

Documentation and Recommendation
n	Full documentation of all processes, procedures, analysis and results

Business Continuity Plan Development
n	Use of information from BIA to create recovery strategy plan
n	Map out strategy:
n	Defining the continuity strategy
n	Document the continuity strategy

Criticality Survey – helps to identify the most critical business functions

IT Department
n	Ensures adequate backup and restoration process
n	Ensures physical security of vital network and hardware components
n	Ensuring sufficient logical security
n	Ensuring adequate system administration

Defining the Continuity Strategy

Elements of Continuity Strategy
n	Computing – needs to preserve hardware and software, communication lines, applications and data
n	Facilities – needs to address use of buildings 
n	People – defined roles in implementing the strategy
n	Supplies and equipment – paper, forms, HVAC, security equipment

Documenting the Continuity Strategy
n	Creation of documentation

Plan Approval and Implementation
Last step plan is implemented
n	Approval by Senior Management – must be able to make informed decisions in the event of a disaster
n	Creating awareness – training and awareness enterprise wide
n	Maintenance of the plan – plans get outdated quickly

Disaster Recovery Planning
n	Comprehensive statement of actions to be taken before, during and after a disruptive event causes loss of Information Systems.
n	Primary objective is to provide an alternate site and return to primary site in a minimal time frame

Goals and Objectives of DRP
n	Provide an organized way to make decisions if a disruptive event occurs
n	Reduce confusion and enhance the ability to deal with crisis
n	Planning and development must occur before the disaster
n	Objectives:
n	Protect the company from major computer services failure
n	Minimize the risk from delays in providing services
n	Guarantee reliability of standby systems through testing
n	Minimize decision making required by personnel during a disaster

n	DRP assumes BIA has been done, now focusing on the steps needed to protect the business.

Data Processing Continuity Planning – planning for disaster and creating plans to cope with it
Data Recovery plan Maintenance – keeping plans up to date

Data Processing Continuity Planning
n	Mutual Aid Agreements – reciprocal agreement
n	Arrangement with another company with similar hardware or software configurations
n	Agreement by both parties, assumes sufficient capacity in time of need (Big Assumption)
n	Should only be considered if no other options, or perfect partner (i.e. subsidiary)
n	Advantages:
n	Very little or no cost
n	If processing requirements are similar it may be workable
n	Disadvantages:
n	Highly unlikely the capacity will exist
n	Severely limits responsiveness and support

Subscription Service
n	Third party commercial services provide alternate backup and processing facilities
n	Most common of the implementations.
n	Three Basic Forms:
n	Hot Site
n	Warm Site
n	Cold Site

Hot Site
n	Requires:
n	Fully configured facility with electrical power, Heating Ventilation and Air Conditioning (HVAC)
n	File and print servers and workstations
n	Applications are installed on the servers
n	Workstations are kept up to date

n	Allows walk in with a data restoration and begin full operations in short time
n	Remote journaling – mirroring transaction processing over high-speed connections may eliminate back up time.
n	Advantages:
n	24/7 availability
n	Exclusivity of use
n	Immediately available
n	Supports short and long term outages
n	Disadvantages:
n	Most expensive
n	Requires constant maintenance of hardware, software, data and applications
n	Adds administrative overhead and can be a strain on resources
n	Service provider may oversell processing capabilities
n	Security of hot site, primary site security must be duplicated

Warm Site
Cross between hot and cold sites
n	Facility with electrical power, Heating Ventilation and Air Conditioning (HVAC)
n	File and print servers may not have workstations, software may not be installed
n	External communications should be installed

n	Advantages:
n	Cost – much less than hot
n	Location – since less control required sites can be more flexible
n	Resources – resource drain is much lower than hot site
Disadvantages:
n	Difference in time required to be up and running

Cold Site
Least ready of all three, but most common
n	Facility with electrical power, Heating Ventilation and Air Conditioning (HVAC)
n	Ready for equipment but no computer hardware on site.
n	Communications links may or may not be ready
n	Not considered adequate because of length of time for recovery
n	Advantages:
n	Cost
Disadvantages:
n	False sense of security

Multiple Centers
n	Processing spread over multiple centers, creating distributed redundancy.  Can be in-house or through reciprocal agreement.
n	Cost is contained, but same issues as Mutual Aid Agreements (reciprocal agreement)

Service Bureaus
n	Contract with service bureau to provide all alternate backup processing. 
n	Advantage – quick response
n	Disadvantage – cost, resource contention during disaster 

Other alternatives:

Rolling mobile backup sites
n	Vendor provides mobile services, mobile homes or flatbed trucks with power and HVAC sufficient for alternate processing.  Considered Cold Site variation.

In-house or external supply of hardware replacements
n	Vendors resupply hardware or internal stockpiling of critical components.
n	Subscription service with vendor for overnight shipping
n	May be OK for Warm site but not Hot site

Prefabricated Buildings
Use of prefabricated (mobile homes).  Very cold site.

Transaction Redundancy Implementations
Fault tolerance and redundancy in Transaction processing

n	Electronic Vaulting – transfer of backup date to off-site location.  Batch process through communication lines
n	Remote Journaling – parallel processing of transactions at remote site.  Live data is posted as it occurs
n	Database Shadowing – live processing of remote journaling but creates more redundancy by duplicating the database sets

Disaster Recovery Plan Maintenance
n	Disaster Recovery Plans often get out of date
n	Changes in technical infrastructure and company structure
n	Plan maintenance must be employed from the outset
n	Audit procedures should report regularly on the plan
n	Version control on all plan copies

Testing of the Disaster Recovery Plan
n	Testing must be conducted in an orderly, standardized fashion, executed on a regular basis
n	No demonstrated recovery ability exists until it is tested
n	Testing verifies the accuracy of the recovery procedures
n	Testing prepares and trains personnel to execute during emergency
n	Testing verifies the processing capability of the alternate backup site

Creating the Test Document
Test document should include:
n	Test scenarios
n	Reasons for the test
n	Objectives of the test
n	Type of tests
n	Testing schedule
n	Duration of the test
n	Specific test steps
n	Who will be the participants
n	The task assignments of the test
n	Resources and services required

n	Test must not disrupt normal business functions
n	Testing should start with easy areas to build skills and confidence
n	Purpose is to find weaknesses, update and retest

The Five Disaster Recovery Plan Types
n	Checklist
n	Structured walk through
n	Simulation
n	Parallel
n	Full-interruption

Checklist
n	Preliminary step to real test, distribute plan for review by business unit managers

Structured Walk Through
n	Business Unit Managers walk through the test plan.  Each step is walked through and marked as performed.

Simulation
n	All personnel with DR responsibilities will meet and go through a practice session
n	Enacts recovery procedures but no alternate processing

Parallel
n	Full test of recovery plan using all personnel.  Primary processing does not stop.  Ensures processing will run at alternate site.  Most common type of recovery plan testing.

Full-interruption
n	Disaster is replicated to the point of ceasing normal operations.  Plan is implemented as if it were a disaster.
n	Scary and can cause its own disaster, but best way to test completely

Disaster Recovery Procedures
Primary elements of the disaster recovery process
n	Recovery team
n	Salvage Team
n	Normal Operations Team
n	Other Recovery Issues

Recovery Team
n	Implement the recovery procedures in a disaster
n	Get critical functions operating at backup site
n	Retrieval of materials from off-site storage, backups, workstations
n	Installs critical systems and applications

Salvage Team
n	Separate from recovery team
n	Returns the primary site to normal operating conditions
n	Safely clean, repair, salvage the primary processing facility

Normal Operations Team
n	Task of Recovery Team, or another separate team
n	Returning production from the alternate site to the primary site
n	Disaster is not over until all operations have returned to their normal location and function.

Other Recovery Issues
n	Interfacing with external groups
n	Municipal Emergency Groups, fire, police, ambulances, EMS.
n	Escalation and interaction should be included in the plan
n	Employee Relations
n	Inherent responsibility to employees and their families
n	Salaries must continue
n	Insurance must be adequate
n	Fraud and crime
n	Fraudsters try to capitalize on the disaster
n	Vandalism and looting may occur
n	Financial Disbursement
n	Expense disbursement
n	Signed and authorized checks will be needed


n	Media Relations
n	Unified response
n	Credible, trained, informed, spokesperson
n	Company should be accessible
n	Control dissemination of information


Under "Named Perils" form of Property Insurance: Burden of proof that particular loss is covered is on Insured 

Maximum Tolerable Downtime (MTD): It is maximum delay businesses can tolerate and still remain viable 

System reliability is increased by:  A higher MTBF and a lower MTTR. 

Valuable paper insurance coverage does not cover damage to: Money and Securities 

A business continuity plan is an example of which of the following? : Corrective control 

Under "All Risk" form of Property Insurance: Burden of proof that particular loss is not covered is on Insurer 

A contingency plan should address:  Residual risks 

Business Continuity and Disaster Recovery Planning (Primarily) addresses the:  Availability of the CIA triad 
 
Domain 9 – Law, Investigation and Ethics
Covers computer crimes, preserving evidence and conducting basic investigations.

Many computer crimes go unreported – difficult to estimate.

Two Categories:
n	Crimes against the computer
n	Crimes using a computer

Most Common Crimes:
n	Denial of Service (DoS)- hogging system resources to point of degraded service
n	Theft or passwords 
n	Network Intrusions – unauthorized penetrations
n	Emanation Eavesdropping – interception of computer terminal images through use of Radio Frequency (RF) Signals.  U.S. Government developed Tempest to defeat this by shielding RF.
n	Social Engineering – social skills to gain information
n	Illegal Content of Material - porn
n	Fraud – using computer to perpetuate crimes, i.e. auctions of non-existent merchandise
n	Software Piracy – illegal copying
n	Dumpster Diving – paper trails
n	Malicious Code – viruses and Trojan Horses
n	Spoofing of IP Addresses – inserting false IP to disguise original location
n	Information Warfare – attacking infrastructure of a Nation, including military and power grid
n	Espionage
n	Destruction or alteration of information
n	Use of readily available Attack Scripts – Script Kiddies, unskilled users
n	Masquerading – pretending to be someone else
n	Embezzlement – Illegally acquiring funds
n	Data-Diddling – modification of data
n	Terrorism

Examples of Crime –
n	DDoS of Yahoo, Amazon and ZDNet in Feb. 2000
n	Love Letter Worm in May of 2000
n	Kaiser – transmissions of personal client information to unintended recipients in Aug. 2000
n	Penetration of Microsoft, access to source code in Oct. 2000
n	Mitnik's attacks against telephone companies 1989, broke into Tsutomo Shimomurs Corp in 1995 and was arrested
n	Wisconsin medical records in 1982
n	Morris internet worm DDoS Cornell Student in 1988
n	Germans working for the KGB accessed US Classified Systems – The Cuckoo’s Egg

Laws have been passed in many countries.  International boundaries cause issues.  Being addressed by United Nations, Interpol, European Union and the G8.

Technology outpaces Law
n	Law enforcement relies on traditional laws against embezzlement, fraud, Denial of Service, wiretapping and digital currency to prosecute.

Many types of legal systems in the world
Common Law – United States, United Kingdom, Australia and Canada
n	Islamic Law
n	Religious Law 
n	Civil Law – France, Germany, Quebec

Common Law – United States
Three Branches of Government
Legislative – makes the statutory laws
Administrative – administrative laws
Judicial – common laws found in court decisions

Compilation of Statutory Law
Arranged in order of enactment or as statutory codes
In the U.S. held in Statutes at Large in the United States Code (U.S.C.)
Usually quoted  “18 U.S.C § 1001 (1992)”
n	The Code Title Number
n	Abbreviation of the Code (U.S.C.)
n	Statutory section
n	Date of the edition

Title 18 of the 1992 Edition of the U.S.C.  - contains Crimes and Criminal Procedures.  Many computer crimes are prosecuted under this title.

US Computer Fraud and Abuse Act – addresses fraud using government computers can be found at 18 U.S.C. § 1030 (1986)

Other Titles Are:
Title 12 – Banks and Banking
Title 15 – Commerce and Trade
Title 26 – Internal Revenue Code
Title 49 - Transportation

Compilation of Administrative Law
Chronologically listed in administrative registers or by subject matter in administrative codes.  Federal Register (Fed. Reg.) and Code of the Federal Register (C.F.R.)
Referenced “12 C.F.R. § 100.4 (1992)
n	The Title Number Federal Register (C.F.R.)
n	Abbreviation of the Code (C.F.R.)
n	Section number
n	Year of publication

Compilation of Common Law - common law from court decisions
n	Common law is compiled as Case Reporters in chronological order and Case Digests by Subject matter

Common Law System Categories – not to be confused with common law from court decisions
n	Criminal Law – Violates government laws for the protection of the people.  Financial penalties and imprisonment
n	Civil Law – wrong inflicted upon an individual or organization results in damage or loss, no prison
n	Administrative Law – standards of performance and conduct, financial penalties and imprisonment

Intellectual Property Law
n	Patent – Provides owner legally enforceable right to exclude others for specified time (U.S. 17 years)
n	Copyright – Protects original works of authorship, can be used for software and databases
n	Trade Secret – Secures confidentiality of proprietary technical and business related information
n	Company must meet requirements:
n	Invested resources to develop the information
n	Valuable to the business
n	Valuable to competitor
n	Non-obvious information
n	Trademark –  establishes word, name, symbol, color or sounds used to identify and distinguish goods

Information Privacy Laws
n	Intent varies widely from country to country
n	European Union - has developed more protective laws for individual privacy
n	Transfer of data from EU to US is prohibited unless equivalent protections are in place
EU Principles Include:
n	Data collected in accordance with law
n	Information cannot be disclosed without consent
n	Records should be accurate and up to date
n	Data should be used for the purpose it was collected
n	Individuals entitled to report of information kept about them
n	Transfer of data is prohibited unless equivalent protections are in place

Health Care Issues:
n	Access controls do not provide sufficient granularity to implement least privilege rule
n	Most off the shelf systems do not have adequate controls
n	Systems must be accessible to outside parties
n	Access to Internet creates potential problems
n	Criminal and civil penalties can be imposed
n	Public perception of large organizations misusing data

Health Care Should follow: (based on E.U. principles)
n	Individual should have ability to monitor stored information about themselves, ability to correct information
n	Data should be used for the purpose it was collected
n	Organization should provide safeguards to ensure data is used for the purpose it was collected
n	Existence of private information should not be kept secret

HIPAA –
U.S. Kennedy-Kassenbaum Health Insurance portability and Accountability Act.  HIPAA effective August 21, 1996.
Addresses Health Care privacy in the U.S.
Still in draft form, required to be implemented soon.
Addresses:
n	The rights of the individual has over information about them
n	Procedures for the execution of such rights
n	The uses and disclosures that should be authorized

Entity must have in place:
n	Standard Safe Guards - must have appropriate administrative, technical and physical safeguards 
n	Implementation of Standard Safe Guards - A covered entity must protect health care information from intentional or unintentional disclosure

Electronic Monitoring
Keystroke monitoring, e-mail monitoring, surveillance cameras, badges and magnetic card keys all allow monitoring of individuals.
Key to monitoring:  Must be done in a lawful manner in a consistent fashion

E-mail monitoring:
n	Inform users that all e-mail is being monitored by displaying log-on banner
n	Banner should state: logging on to system consents user to being monitored.   Unauthorized access is prohibited. Subject to prosecution.
n	Ensure monitoring is uniformly applied
n	Explain acceptable use
n	Explain who can read e-mail and how long it is backed up
n	No guarantee of privacy

Enticement vs. Entrapment
n	Enticement occurs after individual has gained unlawful access to a system, then lured to an attractive area “honey pot” in order to provide time to identify the individual
n	Entrapment encourages the commitment of a crime that the individual had no intention of committing

Computer Security, Privacy and Crime Laws:
n	1970 – US Fair Credit Reporting Act – consumer reporting agencies
n	1970 - US Racketeer Influenced and Corrupt Organization Ace – racketeers influencing business
n	1973 – US Code of Fair Information Practices – personal record keeping
n	1974 – US Privacy Act – applies to federal agencies
n	1980 Organization for Economic Cooperation and Development (OECD) – data collection limitations
n	1984 – US Medical Computer Crime Act – illegal alteration of computerized medical records
n	1984 – (Strengthened in 1986 and 1994) – First US Federal Computer Crime Law – classified defense, felony for classified information
n	1986 (Amended 1996) – US Computer Fraud and Abuse Act – clarified 1984 law, Added three laws:
n	use of federal interest computer to further intended fraud
n	altering or destroying information on federal interest computer that causes $1,000 in loss or medical treatment
n	Trafficking in computer passwords if it affects commerce or allows access to government computers
n	1986 Electronic Communications Privacy Act – prohibits eavesdropping
n	1987 – Computer Security Act – requires federal government to:
n	Provide security-related training
n	Identify sensitive systems
n	Develop security plan for sensitive systems
n	Developed Sensitive But Unclassified (SBU) designation
n	Split responsibility between National Institute of Standards and Technology (NIST) and National Security Agency (NSA)
n	NIST – commercial and SBU
n	NSA – cryptography and classified government and military applications
n	1990 United Kingdom Misuse Act – defines computer related crimes
n	1991 US Federal Sentencing Guidelines – 
n	Unauthorized possession without the intent to profit is a crime
n	Address both individuals and organizations
n	Degree of punishment corresponds to level of due diligence
n	Invoke “prudent man” rule due care of Senior Officials – Civil Law
n	Place responsibility on Senior Management for prevention and detection programs up to $290 Million - Civil Law
n	1992 OECD – Guidelines to serve as Total Security Framework – laws, policies, procedures, training
n	1994 – US Communications Assistance for Law Enforcement Act – requires communications carriers to make wiretaps possible
n	1994 - Computer Abuse Amendments Act – 
n	Changed federal interest computer to a computer used in interstate commerce or communications
n	Covers viruses and worms
n	Includes intentional damage as well as reckless disregard
n	Limited imprisonment for unintentional damage to one year
n	Provides civil action for compensatory damages
n	1995 Council Directive Law on Data Protection for the European Union – declares EU is similar to OECD
n	1996 – US Economic and Protection of Proprietary Information Act – industrial and corporate espionage
n	1996 U.S. Kennedy-Kassenbaum Health Insurance portability and Accountability Act.  HIPAA
n	1996 National Information Infrastructure Protection Act – amended the computer fraud and abuse act patterned after the OECD.
n	GAASSP – Generally Accepted Systems Security Principles (Not laws but accepted principles of the OECD)
n	Computer security supports the business mission
n	Computer security is integral to sound management
n	Computer security should be cost effective
n	System Owners have responsibility outside of their organization
n	Computer security requires a comprehensive integrated approach
n	Computer security should be periodically reassessed
n	Computer security is constrained by societal factors

Pending Laws
n	Uniform Electronic Transactions Act – applies the Federal Electronic Signatures act to the state level
n	Uniform Computer Information Transactions Act – licensing terms on shrink wrapped software

Gramm-Leach-Bliley 
Gramm-Leach-Bliley (PL 106-102) was signed into law on 12 November 1999.  Title V of the law deals with Privacy.  Title V Section 501 establishes policy for the protection of nonpublic personal information.  
Section 501 states, “It is the policy of the Congress that each financial institution has an affirmative and continuing obligation to respect the privacy of its customers and to protect the security and confidentiality of those customers' nonpublic personal information.”  

The law further states, financial regulatory agencies/authorities will “establish appropriate standards for the financial institutions subject to their jurisdiction relating to administrative, technical, and physical safeguards:
(1) to insure (sic) the security and confidentiality of customer records and information;
(2) to protect against any anticipated threats or hazards to  the security or integrity of such records; and
(3) to protect against unauthorized access to or use of such records or information which could result in substantial harm or inconvenience to any customer.”

Investigation
Also known as computer forensics – collecting information from and about computer systems that is admissible in a court of law.

Computer Forensic Issues
n	Compressed timeframe for investigation
n	Information is intangible
n	Investigation may interfere with normal business operations
n	May find difficulty in gathering evidence
n	Co-mingling of live production data and evidence
n	Experts are required
n	Locations may be geographically in different jurisdictions
n	Differences in law and attitude
n	Many jurisdictions have expanded definitions of property to include electronic information

Evidence
n	Gathering, control and preservation are critical
n	Subject to easy modification without a trace, must be carefully handled though its life cycle.
n	Chain of Command - must be followed
n	Chain of Command components:
n	Location of evidence
n	Time evidence obtained
n	Identification of individual who discovered evidence
n	Identification of individual who obtained evidence
n	Identification of individual who controlled/maintained possession of evidence

Evidence Life Cycle
n	Discovery and recognition
n	Protection
n	Recording
n	Collection
n	Collect all relevant storage media
n	Make image of hard disk before removing power
n	Print out screen
n	Avoid degaussing equipment
n	Identification (tagging and marking)
n	Preservation
n	Protect from magnetic erasure
n	Store in proper environment
n	Transportation
n	Presentation in court
n	Return to evidence owner

Evidence Admissibility
n	Evidence must meet stringent requirements.
n	Must be relevant, legally permissible, reliable, properly identified and preserved
n	Relevant – must be related to the crime, shows crime has been committed
n	Legally Permissible – obtained in lawful manner
n	Reliable – not been tampered or modified
n	Properly Identified – identified without changing or damaging evidence
n	Preservation – not subject to damage or destruction
n	Make backups, write protect, take digital signatures of files or disk sectors

Types of Evidence
n	Best Evidence – Original or primary evidence rather than a copy
n	Secondary evidence – a copy of evidence, or description of contents
n	Direct Evidence – proves or disproves a specific act based on witness testimony using five senses
n	Conclusive Evidence – incontrovertible, overrides all evidence
n	Opinions Two Types:
n	Expert – may offer opinion based on expertise and facts
n	Nonexpert – may testify only to the facts
n	Circumstantial – inference on other information
n	Hearsay – not based on first hand knowledge, not admissible in court, often computer generated reports fall under this rule.
n	Exceptions to Hearsay Rule:
n	Made during the regular conduct of business with witnesses
n	Made by a person with knowledge of records
n	Made by person with knowledge
n	Made at or near time of occurrence of act
n	In the custody of the witness on regular basis

Searching and Seizing Computers
U.S. D.O.J. Computer Crime and Intellectual Property Sections (CCIPS) has issued the publication “Searching and Seizing Computers and Obtaining Evidence in Criminal Investigations”.
Sites the following US Codes:
n	18 U.S.C. § 12510 - Definitions
n	18 U.S.C. § 1251 – interception and disclosure of wire, oral or electronic communications
n	18 U.S.C. § 2701 – unlawful access to stored communications
n	18 U.S.C. § 2702 – disclosure of contents
n	18 U.S.C. § 2703 – requirements for governmental access
n	18 U.S.C. § 2705 – delayed notice
n	18 U.S.C. § 2711 – definitions
n	18 U.S.C. § 2000aa – searches and seizures by government officers and employees in connection with the investigation of a crime

Export Issues with Technology
n	In July of 2000 U.S. relaxed its encryption export policy to certain countries.
n	American companies can export encryption to any end user.
n	Eliminated third day of waiting period when exporting

Conducting the Investigation
n	Corporate investigation should include Management, corporate security, Human Resources, legal department and other appropriate staff.
n	May prompt retaliatory acts from the investigate, important to plan ahead
n	Committee should be set up before hand to address the following issues:
n	Establishing liaison with law enforcement
n	Deciding when and if to bring in law enforcement (FBI and Secret Service)
n	Setting up means of reporting computer crimes
n	Establishing procedures for handling reports of computer crimes
n	Planning and conducting investigations
n	Involving senior management and corporate security, Human Resources, the legal dept.
n	Ensuring proper collection of evidence

n	U.S. Federal Requirements requires crimes to be reported.
n	U.S. government must obtain warrant to search for evidence under the 4th amendment. Must be probable cause.
n	Private individuals can conduct a search without a warrant.
n	Exigent Circumstances Doctrine – (Probable Cause) then do not need a warrant.

Good sources of evidence include:
n	Telephone records
n	Video cameras
n	Audit trails
n	System logs
n	System backups
n	Witnesses
n	Results of surveillance
n	E-mails

MOM
n	Motive
n	Opportunity
n	Means

Interview:
n	If interviewing do not give information away to suspect
n	Questions should be scripted
n	Don’t use original documents in the interview

Liability
1991 US Federal Sentencing Guidelines
n	Unauthorized possession without the intent to profit is a crime
n	Address both individuals and organizations
n	Degree of punishment corresponds to level of due diligence
n	Invoke “prudent man” rule due care of Senior Officials – Civil Law
n	Place responsibility on Senior Management for prevention and detection programs up to $290 Million

Due Care Requirements:
n	Means to prevent computer resources from being used as a source of attack on another organization
n	Relates to proximate causation – part of a chain that results in negative consequence
n	Backups
n	Scans for malicious code
n	Business Continuity and Disaster Recovery
n	Local and remote access control
n	Elimination of unauthorized insecure modems
n	Security polices and procedures
n	Ensuing Confidentiality, Integrity and Availability
n	Assessing responsibilities to third parties
n	Established incident response capability

Downstream liabilities: When companies come together to work in an integrated manner, special care must be taken to ensure that each party promises to provide the necessary level of protection, liability and responsibility needed which should be clearly defined in the contracts that each party signs.

Due Care: Steps that are taken to show that a company has taken responsibility for the activities that take place within the corporation and have taken the necessary steps to help protect the company, its resources and employees.

Due Diligence: Continual activities that make sure the protection mechanisms are continually maintained and operational.

Prudent man rule: To perform duties that prudent people would exercise in similar circumstances.

Criteria for evaluating legal requirements:
C – cost of implementing the control
L – estimated loss from exploitation
If – C < L, then a legal liability exists.

Incident Handling should address:
n	What constitutes an incident
n	How should an incident be reported
n	To who should an incident be reported
n	When should management be informed of an incident
n	What action should be taken if an incident occurs
n	Who should handle the response to the incident
n	How much damage was caused by the incident
n	What data was damaged by the incident
n	Are recovery procedures required
n	What type of follow up or review is required
n	Should additional safeguards be implemented

Establish a CIRT – Computer Incident Response Team

Ethics
Certified professionals are morally and legally held to a higher standard.
Should be included in organizational computing policy

ISC2 Code of Ethics:
CISSPs Shall:
1.	Conduct themselves with highest standards of ethical, moral and legal behavior
2.	Not commit any unlawful or unethical act that may impact the reputation of the profession
3.	Appropriately report unlawful behavior
4.	Support efforts to promote prudent information security measures
5.	Provide competent service to their employers and clients; avoid conflicts of interest
6.	Execute responsibilities with highest standards
7.	Not misuse information in which they come into contact with during their duties

The Computer Ethics Institute Top Ten: (What is this crap doing in here?)
1.	Not use a computer to harm others
2.	Interfere with other’s computer work
3.	Snoop around other files
4.	Use a computer to steal
5.	Use a computer to bear false witness
6.	Not copy or use proprietary software
7.	Not use others computer without permission
8.	Not appropriate others intellectual output
9.	Think about social consequences of the programs you write
10.	Ensure considerations and respect for others

Internet Activities Board (IAB)
“Internet Activity Should be treated as a privilege”
Unacceptable actions:
n	Seeks to gain unauthorized access to resources of the Internet
n	Disrupts intended use of the internet
n	Wastes resources
n	Compromises privacy of others
n	Involves negligence in conduct of Internet Experiments

US Dept. Of Health, Education and Warfare
Fair information practices, individually identifiable information
n	No personal record keeping on systems that are secret
n	Way for person to find out what information is contained and how it is used
n	Way for person to prevent information from being used for other purposes than originally intended
n	Organizations must ensure reliability of data 

Phone Phreakers
n	Blue boxing - A device that simulates a tone that tricks the telephone company’s system into thinking the user is authorized for long distance service, which enables him to make the call.
n	Red boxes - Simulates the sound of coins being dropped into a payphone.
n	Black boxes - Manipulates the line voltage to receive a toll-free call.  

Domain 10 – Physical Security

Threats, Vulnerabilities and Countermeasures
n	Goal is to protect resources including, personnel, the facility in which they work, data, equipment, support systems, and media.

Threats to Physical Security
Risks to Physical Security 
n	Interruptions in providing computer services – Availability
n	Physical Damage – Availability
n	Unauthorized disclosure of information – Confidentiality
n	Loss of control over the system – Integrity
n	Physical theft – Confidentiality, Availability, Integrity

Threats to Physical Security
n	Emergencies
n	Fire and smoke
n	Building collapse
n	Utility loss
n	Water Damage
n	Toxic Materials
n	Natural Disasters
n	Earth Quakes
n	Storm Damage
n	Human Intervention
n	Sabotage
n	Vandalism
n	War
n	Strikes

n	Seven major sources of physical loss – from  “Fighting Computer Crime”
1.	Temperature – extreme variations in heat or cold
2.	Gases – war gases, commercial vapors, humidity, dry air, fuel vapors
3.	Liquids -- water and chemicals
4.	Organisms – viruses, bacteria, people, animals, insects
5.	Projectiles – meteorites, falling objects, cars, truck, bullets, rockets
6.	Movement – collapse, shearing, shaking, vibration, slides
7.	Energy Anomalies – electric surges, magnetism, static electricity, radio waves, micro waves

Controls for Physical Security
Two areas:
n	Administrative
n	Physical and Technical

Administrative Controls
n	Benefits from the proper administrative steps
n	Emergency procedures, personnel control, proper planning, policy implementation

Facility Requirements Planning – need for planning of security early on in construction
Choosing a Secure Site
n	Visibility – what kind of neighbors, external markings, low visibility is the key
n	Local Considerations – near hazards, high crime areas
n	Natural Disaster – on a fault line, in a flood plain
n	Transportation – excessive air or highway and road traffic
n	Joint Tenancy – are environmental controls shared
n	External Services – proximity of local emergency services

Designing a Secure Site
n	Walls – acceptable fire rating, media rooms should have a high fire rating
n	Ceilings – weight bearing and fire rating
n	Floors:
n	Slab – Physical weight the concrete slab can bear and its fire rating
n	Raised – fire rating, electrical conductivity, non conducting surface material
n	Windows – not acceptable in the data center, if so translucent and shatterproof
n	Doors – must resist forcible entry, clear emergency exits, doors should open in an emergency (fail-soft)
n	Sprinkler System – location and type of suppression system
n	Liquid and gas lines – shutoff locations, water drains should be “positive” carry away from the building
n	Air Conditioning – AC should have dedicated power circuits, Location of Emergency Power Off (EPO) switch, should provide outward positive air pressure to prevent contaminants
n	Electrical Requirements – backup alternate power, dedicated circuits, access controls over panels

Facility Security Management
Audit Trails and Emergency Procedures

Audit Trails – log of events, systems may have many audit logs each capturing specific information
n	Access logs should contain:
n	Date and Time Access attempted
n	Whether the attempt was successful or not
n	Where was access granted (which door)
n	Who attempted Access
n	Who modified access privileges at the supervisor level
n	Some trails can send alerts
n	Audit Trails are detective not preventative

Emergency Procedures
Clearly documented, readily accessible and updated periodically
n	Should include:
n	Emergency Shutdown procedures
n	Evacuation procedures
n	Employee training, awareness and periodic drills
n	Periodic System tests

Administrative Personnel Controls
Implemented commonly by the HR department during hiring and firing
n	Pre-employment screening
n	Employment references, educational history
n	Background checks, credit
n	On going employee checks
n	Security clearances – if required
n	Ongoing evaluations and reviews
n	Post-employment
n	Exit interview
n	Removal of network access
n	Return of computer inventory, laptops

Environmental and Life Safety
Sustain computer and personnel operating environment
Three focus areas:
n	Electrical power
n	Fire detection and suppression
n	Heating Ventilation and Air Conditioning

Electrical power

Electrical Power Terminology	Description
Fault	Momentary loss of power
Blackout	Complete loss of power
Sag	Momentary low voltage
Brownout	Prolonged low voltage
Spike	Momentary high voltage
Surge	Prolonged high voltage
Inrush	Initial surge of power
Noise	Steady interference
Transient	Short duration of line noise
Clean	Non-fluctuating power
Ground	One wire is grounded

Clean steady power supply - Most common threats are noise, brown outs, and humidity

Noise - Presence of electrical radiation in the system interferes with distribution of clean power

Several Types of Noise:
n	Most common is Electromagnetic Interference (EMI) and Radio Frequency Interference (RFI)
n	EMI is caused by the generation of radiation due to charge differences between the hot, neutral and ground wires.
n	Two common types of Electromagnetic Interference - EMI are:
n	Common Mode noise - the generation of radiation due to charge differences between the hot and ground wires
n	Traverse Mode Noise: the generation of radiation due to charge differences between the hot and neutral wires

n	Radio Frequency Interference (RFI) is generated by the components of an electrical system, can damage equipment

Protective measures for noise:
n	Power Line Conditioning
n	Proper Grounding
n	Cable shielding
n	Limiting exposure to magnets, fluorescent lights, motors and space heaters

Brownouts
Brownout is a prolonged drop in supplied usable voltage; can do serious damage to sensitive equipment
n	American National Standards Institute allows:
n	8% drop between building meter and the power source
n	3.5% drop from the meter to the wall
n	Surges and spikes as power comes back on line can also cause problems.
n	Surge suppressors should protect all equipment and critical components require UPS.

Humidity
n	The ideal Operating Range is between 40 to 60 percent.
n	High humidity above 60% can cause condensation on parts.  Also can cause corrosion of components
n	Silver plating goes to copper circuits impeding the electrical efficiency
n	Low humidity less than 40% increase static electricity
n	A static charge of 4,000 volts is possible under normal humidity on a hard wood floor
n	Charges up to 20,000 volts or more are possible under very low humidity with non-static free carpeting

Static Charge Volts	Damage
40	Sensitive circuits
1,000	Scramble monitor display
1,500	Disk drive data loss
2,000	System shutdown
4,000	Printer jam
17,000	Permanent chip damage

Control to prevent Static Electricity
n	Anti-static sprays where possible
n	Anti static flooring
n	Proper grounding
n	Anti-static tables
n	HVAC should maintain proper humidity levels

Fire Detection and Suppression

Three elements to sustain fire:
n	Oxygen
n	Heat - temperature
n	Fuel 

Class	Description	Suppression Medium
A	Common combustibles	Water or soda acid
B	Liquid	CO2, soda acid, Halon
C	Electrical	CO2 or Halon
D	Combustible metals	Dry powder

n	Water – suppresses temperature required to sustain fire
n	Soda Acid – suppressed the fuel
n	CO2 – Suppresses the oxygen
n	Halon – suppresses through chemical reaction that kills the fire

Fire Detectors
n	Heat sensing – detects one of two things:
n	Temperature reaches specified level (less false positives)
n	Temperature rises quickly
n	Flame Actuated – fairly expensive
n	Sense infrared energy of flame or pulsation of the flame
n	Smoke Actuated – two types
n	Photoelectric devices triggered by variation in light hitting photoelectric cells
n	Radioactive device goes off when ionization current is created by radioactive reaction to smoke

Fire Extinguishing Systems
Wet Pipe
n	Sprinkler always contain water
n	At 165 ° F - fusible link in nozzle melts
n	Most reliable
n	Subject to leaking and freezing

Dry Pipe
n	No water standing in the pipe
n	Air is blown out and water is released
n	Time delay can allow systems to power down

Deluge 
n	Dry pipe system
n	Large Volume of Water
n	Not good for computer equipment

Preaction
n	Most recommended for computer room
n	Combines wet and dry
n	Charges pipe when heat is detected
n	Releases water when - fusible link in nozzle melts

Gas Discharge
Pressurized inert gas released through raised floor
n	Carbon Dioxide CO2
n	Halon 1211 – does not require sophisticated pressurization
n	Halon 1301 - requires sophisticated pressurization
n	FM –200 is now most common Halon replacement

Carbon Dioxide CO2
n	Colorless and odorless gas
n	Removes oxygen and can be lethal if all oxygen is removed
n	Used in unmanned facilities
n	If used in manned system alarm must allow adequate time to evacuate or cancel

Portable Extinguishers should be located:
n	Commonly located exits
n	Clearly marked with their fire types
n	Checked regularly

Halon – at one time was considered perfect suppression medium
n	The two Types
n	Halon 1211 – liquid streaming agent used in portable extinguishers
n	Halon 1301 – gaseous agent used in fixed total flooding
n	Not harmful to equipment
n	Mixes thoroughly with air
n	Spreads extremely fast
n	Problems:
n	Can not be breathed safely in concentrations greater than 10%
n	Fires greater than 900° F it degrades to toxic chemicals Hydrogen Fluoride, Hydrogen Bromide and Bromine
n	Must allow adequate time to evacuate or cancel
n	Ozone depleting due to use of CFCs.  Very high ozone depleting potential
n	No new Halon 1301 installations allowed
n	Existing encouraged to replace
n	Federal law prohibits production of Halon
n	Halon 1211 is being replaced
n	Halon 1301 is being banked for future use

Common EPA replacements:
n	FM-200
n	CEA-410
n	NAF-S-III
n	FE-13
n	Argon
n	Inergen
n	Low Pressure Water Mists

Contamination and Damage
n	Smoke
n	Water
n	Heat
n	Suppression Medium

Temperature Damage Points
n	Computer Hardware - 175° F
n	Magnetic Storage - 100° F
n	Paper Products - 350° F

Heating Ventilation and Air Conditioning
n	Designate who is responsible
n	Clear escalation step in case of problems

Physical Technical Controls
Physical site security
n	Guards
n	Dogs
n	Fencing
n	Lighting
n	Locks
n	CCTV

Guards
n	Can make judgments and adjust to rapidly changing conditions
n	Provide deterrent capability
n	Response and control
n	Reception and escort
n	Especially useful in personnel safety issues
n	Drawbacks:
n	Availability – human intervention
n	Reliability – pre-employment screening not foolproof
n	Training – subject to social engineering, not always up to date
n	Cost – expensive

Dogs
n	Loyal and reliable
n	Keen senses
n	Especially useful in Perimeter control
n	Drawbacks:
n	Cost – expensive
n	Insurance – liability

Fencing
n	Primary means of boundary control

Height	Protection
3’ to 4’  (1 meter)	Deters casual trespasser
6’ to 7’ (2 meters)	Too hard to climb easily
8’ with 3 strands of barbed wire (2.4 meters)	Deters intruders

Mantrap — physical access control routed though a set of double doors that may be monitored by a guard


Lighting
n	Lighting types – floodlights, street lights, and searchlights
n	8 feet high with 2 foot candle

Locks
n	Two Types Preset and Programmable
n	Preset Locks – Typical Door Locks, must remove lock to change key
n	Programmable – Mechanical or electronic, dial combination lock

Cipher lock - Keypad, numbers change randomly

Closed Circuit Television
n	Visual surveillance
n	Record for analysis
n	Photographic or Electronic
n	Monitoring - preventative control
n	Recording - detective control

Facility Access Control Devices
n	Security Access Cards
n	Two Types:
n	Photo image – dumb
n	Digitally Encoded – smart

Photo Image Cards
n	Simple ID cards
n	Require decision by guards

Digitally Encoded Cards
n	Contain chips or magnetic stripes
n	Card reader makes decisions as to access
n	Can provide logging of activity
n	Multi level access groupings
n	Smart Card -  ATM Card may require PIN
n	Smart Card may be coupled with a token

Wireless Proximity Readers
n	Does not require physically inserting the card
n	Card reader senses the card
n	Two Types:
n	User Activated – transmits keystroke sequence to a wireless keypad reader
n	System Sensing – senses card
n	Passive Devices – card contains no battery, senses electromagnetic field of reader and transmits frequency using power of reader
n	Field Powered Devices – contain active electronics on the card
n	Transponders - Both card and reader contain active electronics, transmitter, battery
n	Reader sends signal, card sends signal back









Card Types
Type of Card	Description
Photo ID	Facial photograph
Optical coded	Laser burned lattice of digital dots
Electric circuit	Printed chip on the card
Magnetic stripe	Stripe of magnetic material
Magnetic strip	Rows of copper strings
Passive electronic	Electrically-tuned circuitry read by RF
Active electronic	Badge transmits encoded electronics

Biometric Devices
n	Are physical access devices

Intrusion Detection Alarms
n	Identifying attempts to access a building
n	Two most common types:
n	Photoelectric sensors 
n	dry contact switches

Photoelectric sensors
n	Receive beam of light from tight emitter
n	Can be visible light, white light or infrared
n	Alarm sounds if beam is broken
n	Can be avoided if seen
n	Invisible Infrared is often used
n	Employing substitute light source can fool sensor

Dry Contact Switches
n	Most common
n	Metallic foil tape on windows and doors
n	Easy and cheap

Motion Detectors
Wave Pattern
n	Generate frequency wave pattern
n	Sound alarm if disturbed
n	Can be low frequency, ultrasonic, or microwave

Capacitance 
n	Monitor electrical field surrounding object
n	Spot protections within a few inches of the object
n	Not for entire room
n	Penetration of field changes capacitance

Audio Detectors
n	Passive, no generation of fields
n	Simply monitor room for abnormal noise
n	High number of false positives

Alarm Systems
Local Alarm Systems
n	Rings an audible signal
n	Must be protected from tampering
n	Audible for at least 400 ft
n	Requires guards to respond locally

Central Alarm Systems
n	Private security firms
n	Central station
n	Offer CCTV monitoring
n	Reporting
n	Commonly 10 minutes or less travel time

Proprietary Alarm Systems
n	Similar to central
n	The company owns monitoring
n	Like local but with features of the central system

Auxiliary Station Systems
n	Any of the previous three may have auxiliary alarms ring at the fire or police station.
n	Need permission from local authorities

Other Requirements:
Line Supervision
n	Line is monitored to prevent tampering to subvert the alarm system.

Power Supplies
n	Alarms should have backup power for a minimum of 24 hours

Computer Inventory Control
n	Control of equipment from theft
n	PC Control and laptop control

PC Control
n	Cable locks – anchor the PC to the desk
n	Port Controls – secure data ports (i.e. floppy drive) or serial or data ports and prevent their use
n	Switch Controls – cover for on/off switch which prevent user from switching off file servers
n	Peripheral switch controls – lockable switches prevent keyboard from being used
n	Electronic Security Boards – inserted into a PC slot require password to boot, also included in BIOS

Laptop Control
n	Encrypt the drive

Media Storage
n	Proper disposal

Require storage, destruction or reuse:
n	Data backups
n	CDs
n	Diskettes
n	Hard Drives
n	Paper printout

Common Storage areas:
n	On-Site – areas within the facility
n	Off-site – areas outside the facility, data backup service
n	Examine vendor security





Data Destruction and Reuse
n	Must reformat seven times according to TCSEC Orange Book standards
n	Shredders should crosscut
n	Military will burn reports

Object Reuse
n	Clearing – overwriting data media to be reused in same environment
n	Purging – degaussing or overwriting to be used in another environment
n	Destruction – completely destroying

Common Problems
n	Erasing just deletes file header not data
n	Damaged sectors may not be over written
n	Rewriting may not write over all data areas, (slack space)
n	Degauser equipment failure
n	Inadequate number of formats



