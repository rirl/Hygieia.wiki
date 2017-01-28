The pages in this part of my wiki contains a running set of entries related to my experience in standing up [Hygieia.](https://developer.capitalone.com/opensource-projects/hygieia)

**Goals:**

1. To create a operational instance of Hygieia in my Home DevOps lab.
2. To document the details of the process, as a reference that may be useful to others.
3. To produce an automated set of scripts that can be used to replicate the setup and tuning.

**Basics: Lab Architecture**
* [VirtualBox](https://www.virtualbox.org/) based VM for Hygieia and GIT.
* Hygieia: [Fedora Workstation 25 (64)](https://getfedora.org/en/workstation/) 

            8 gB RAM; 16 gB root, 12 gB swap; 32 gB user; 60 gB TOTAL.

* GIT:     [GITLab CE](https://gitlab.com/gitlab-org/gitlab-ce) on [CentOS 7 (64)](https://www.centos.org/)

           8 gB RAM; 100 gB TOTAL. 
          
**Physical Capacity and other DevOps Lab Systems**
  
     Host: Alien 17 with 32 gB RAM with recent [i7 Processor](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Core+i7-7700HQ+%40+2.80GHz&id=2906)