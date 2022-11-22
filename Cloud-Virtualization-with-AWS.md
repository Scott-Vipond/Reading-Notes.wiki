Cloud Virtualization with AWS

Virtualization is the ability to create, manipulate, and run multiple computers in various configurations and operating system from a single computer.  Extend this concept farther to a cloud infrastructure that creates IaaS (infrastructure as a service) and you can deploy and entire company’s network worth of virtualized machines running on a remote server.

Amazon offers Amazon Elastic Compute Cloud (EC2) which provides IaaS by using a Xen hypervisor to control the virtual environment.  The environment necessary to meet the business needs is flexible and can be expanded based on the current needs of the client.  This on demand elasticity is an exceptionally agile approach to a client’s needs and to balance the load of the traffic flows.  Amazon offers the EC2 in a “pay as you go” service, so you are only paying for the amount of computing you use as it expands and contracts to the client’s needs.

Accessing these virtual machines and using IaaS requires privileged accounts and access control strategies for the system administrators.  Cloud based access control and security requires a different view as the resources on the cloud server are shared between different clients and organizations which is very different from the physical security of a network in an occupied building.

As with any network, access should be at the level of least privilege necessary for the user to accomplish their work.  There is no need for every employee to have superuser or admin access.  Additionally, there is no need for a system admin to constantly be working in a elevated admin account when a regular user account would suffice.  Additionally, on-demand or just-in-time elevated access can be granted to authenticated users but further authentication to provide the necessary access to programs and features while still maintaining a least privilege approach.


Related Readings:

https://www.joe0.com/2017/06/11/importance-of-virtualization-in-the-amazon-ec2-cloud/

https://www.google.com/amp/mobile.nytimes.com/2016/02/28/magazine/what-google-learned-from-its-quest-to-build-the-perfect-team.amp.html

https://www.nytimes.com/2016/02/28/magazine/what-google-learned-from-its-quest-to-build-the-perfect-team.html (unable to read too many free articles completed already)



Related Videos:

https://www.aws.training/Details/eLearning?id=29700 (EC2 Video Only)