I started my literature review by evaluating my own organization's open source standards and guidelines.  I accomplished this through an internal website, wiki, FAQ pages, and preliminary discussions with staff who had some connection to the open source community.   I quickly realized that I would be unable to focus directly on my organization without possibly disclosing proprietary information and decided to broaden the topic to be inclusive of federally funded research and development centers (FFRDCs).

On the advice of Professor Wasserman, I expanded my investigation to include guides and resources made available by the TODO Group.   I first visited [The Evolution of the OSPO Study](https://linuxfoundation.org/tools/the-evolution-of-the-open-source-program-office-ospo/), a case study collaboration between the TODO Group and Linux Foundation.  The case study outlines the TODO GROUP for stages of OPSO maturity and what contribution is expected at each level.  A checklist is also present for quick reference.

![](https://blog.opensource.org/wp-content/uploads/2022/08/878ea5fb-5255-4e63-b05f-36094d109086_Untitled.png)
Figure 1: Four Stages of the OSPO - Chris Aniszczyk, Chief Technology Officer, Linux Foundation, Co-Founder, TODO Group With a foreword by Jim Zemlin, Executive Director, The Linux Foundation

New to the idea of an Open Source Project office I decided to search if any of the 42 FFRDCs had an OSPO and was unable to locate definitive proof of existence, although I speculate University FFRDCs may share OPSO++ through the parent University.  An [OSPO++](https://ospoplusplus.com/) "is a network and community of collaboration open source program offices in universities, government, and civic institutions". John Hopkins was the first University to open an OSPO in the United States. On June 26, 2022, Carnegie Mellon announced that the [Sloan Foundation will fund a new office to support Open Source Activities](https://www.cmu.edu/news/stories/archives/2022/july/sloan-foundation-funds-new-office-to-support-open-source-activities.html),  including an OSPO++ which will include guidance for its own FFRDC The Software Engineering Institute.
I found it initially difficult to apply the TODO Maturity Model to FFRDCs, its ambiguity was not an ideal fit for organizations with rigid structures heavily controlled by sponsor guidelines.  While applying the checklist many FFRDCs could make the argument that they are level 3, but after reading the study I surmise that is not the intent.

![](https://www.wipro.com/content/dam/nexus/en/innovation/infographics/open-source-maturity-model-for-enterprises-fig1_desktop.png)

Figure 2: OSPO Checklist Chris Aniszczyk, Chief Technology Officer, Linux Foundation, Co-Founder, TODO Group With a foreword by Jim Zemlin, Executive Director, The Linux Foundation
 #I went searching for an additional model with further granularity and found the [WIPRO Open Source Maturity Model](https://www.wipro.com/innovation/what-open-source-maturity-model-can-do-for-your-enterprise/).
![](https://www.opensourceforu.com/wp-content/uploads/2022/03/Figure-3-Open-source-maturity-model-sample-output-1.jpg)

Figure 3: Wipro's Open Source Maturity Model for Enterprises
  
The TODO and Wipro models are very similar, but I felt the clearer language of the Wipro was easier to align to FFRDCs.  
The TODO Group also provides an extensive list of best practices. TODO site contains 13 best practices, I have hand selected the practices that tie back to an FFRDC, and I would encourage you to consult them all

[Using Open Source Code ](https://todogroup.org/guides/using-open-source/)– Detailing the responsible use of an open source.  Why you should track and review code.  Compliance roles and responsibilities.  Establishing a policy for using open source code.  A process for reviewing code and version control.

[Participating in Open Source Communities](https://todogroup.org/guides/participating/) – This is difficult in an FFRDC, and I would highly recommend checking with your organization for its policies and procedures to ensure you remain compliant with any sponsor guidelines.  This section details how to contribute to an organization from an enterprise perspective and how to be a good citizen in an OSS community.

[Recruiting Open Source Developers ](https://todogroup.org/guides/participating/)– The limitations of how an FFRDC may contribute to Open Source without violating sponsor agreements may discourage recruiting, but this guide is worthwhile investigating.  Many organizations are interested in diversifying staff, as an FFRDC transitioning nonrestricted research to the public is part of the mission.  So it makes sense to learn when to recruit and when to train, and how to retain open source developers.

[Starting an Open Source Project ](https://todogroup.org/guides/starting/)– As an FFRDC I would recommend that you first check with your organization before implementing any recommendations to ensure sponsor alignment.  This guide goes into the why, when, and where of creating an open source project from an enterprise perspective.  Planning the project, creating a business case, allocating resources, quality assurance, launching a project, and legal review and licensing.  Again I would highly suggest using this document as research to have a productive conversation with your organization's OSS stakeholders.

[Shutting Down an Open Source Project](https://todogroup.org/guides/shutting-down/) – Working at an FFRDC you will inevitably have to sunset software.  Sometimes a period of funding performance ends, while other times the sponsor decides the work is mature and should be transitioned to the public.  Planning an OSS lifecycle is important to set internal and community expectations, while protecting your organization's reputation.  

[Building Leadership in an Open Source Community](https://todogroup.org/guides/building-leadership/) – This guide covers tips for being a good leader in open source communities.  As an FFRDC the technology you create is intended to allow the public to quickly transition the product.  Being a leader is being a good OSS citizen, employing governance policies, creating an open culture, and promoting sourcing. Roles are also included in this guide but I would suggest checking with your organization before implementing anything from this guide.

[Marketing Open Source Projects ](https://todogroup.org/guides/marketing-open-source-projects/)– This is another guide I would suggest using as a study aid to promote a positive conversation in your organization to ensure Sponsor compliance.  This guide goes into promoting an OSS project to attract contributors and raise project exposure.
      
	TODO Group covers open source mainly from an enterprise perspective so I decided to look to see if the Department of Defense (DoD) had any information related to the consumption and creation of open source and was extremely surprised at the information I found.  For the majority of my career, I believed in a rumor that the DoD had little interest in open source and actively discouraged it. I know that now that rumor is malicious misinformation. The U.S. Department of Defense Chief Information Officer maintains the [DoD Open Source Software FAQ](https://dodcio.defense.gov/open-source-software-faq/).  The page is designed to educate government employees and contractors on the policies and legal issues regarding open source software.  This is one of the most mind-blowing resources I have ever encountered as an FFRDC employee.  The wealth of knowledge included in this FAQ provides a roadmap for how any government employee or contractor can leverage OSS.  I will put another reminder that despite the information in this FAQ you should always check with your organization before implementing any lessons learned.

The FAQ begins with an OSS definition, citing [Public Law 115-232](https://www.congress.gov/115/plaws/publ232/PLAW-115publ232.pdf):  "software for which the human-readable source code is available for use, study, re-use, modification, enhancement, and re-distribution by the users of such software".  As well as software licenses that have been reviewed and approved to conform to the DoDs definition of OSS.

* The DoD considers most OSS as [commercial](https://www.csiac.org/journal-article/open-source-software-is-commercial/) off-the-shelf (COTS).

* The DoD believes OSS software is developed by experienced developers.

* OSS does not apply to the Buy American Act.

* In general OSS software licenses are legally enforceable.

* Legal analysis is required to determine if OSS software licenses are compatible.

* OSS licenses and approaches can be used for material other than software, and cite [Creative Commons](http://creativecommons.org/) and [Wikipedia](http://www.wikipedia.org/) as examples.

* OSS License enforcement actions are based on copyright violations

* The DoD does use OSS software, even for security functions.

* The DoD states that hiding source code does not make software safer but does inhibit third parties from responding to vulnerabilities.

*  Believe that open source and commercial software have risks of malicious code being embedded.

* The country of origin of the software is the place where the software is converted into object code, which grants a waiver from Buy American restrictions.

* The DoD believes OSS to be as good or better than commercial software.

* A contractor may develop a deliverable leveraging an existing OSS project, as long as the license offered is public.

* There is no law forbidding the DoD from using software licensed under the GNU General Public License (GPL).

* The DoD provides a recommended reading list for how to evaluate OSS but believes you should evaluate it like you would any other option.

* You are not required to have commercial support for OSS.

* The DoD believes it is risky not to consider OSS software.

* Education staff is key to OSS License compliance.

* The government has released OSS projects to the public.

* Government employees and contractors can contribute and release code to OSS projects, some restrictions may apply.  Consult the FAQ and your organization for more details

* Generally releasing software under OSS software counts as commercializing.  Again the government views OSS as commercial software.

* The license you release OSS depends are your need, check the FAQ and with your organization for more details.

* The first step to creating an open source project is getting approval for release. The list in the sub-bullet is sourced directly from the FAQ.

* Use a common OSS license well-known to be OSS (GPL, LGPL, MIT/X, BSD-new, Apache 2.0) – don't write your license

* Establish project website. Typically this will include a source code version management system, a mailing list, and an issue tracker.

* Document the project's purpose, scope, and major decisions - users must be able to quickly determine if this project might meet their needs.

* Use typical OSS infrastructure, tools, etc. Requiring the use of very unusual development tools may impede development unless those tools provide a noticeable advantage.

* Maximize portability, and avoid requiring proprietary languages/libraries unnecessarily. The more potential users, the more potential developers.

* The released version Must run. Small-but-running is better than big-and-not.

* Establish vetting process(es) before the government will use updated versions (testing, etc.)

* Determine if there will be a government-paid lead.

* OSS software should be released using conventional formats that are easy to install.

* Yes, you can use government trademarks, service marks, and certification marks.