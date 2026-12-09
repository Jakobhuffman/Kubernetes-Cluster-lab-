## Container & Kubernetes Security Hardening 

By Default Kubernetes containers run as root user (UID 0) inside the container namespace 
within the containers they have a read-write root filesystem privledges allowing attackers to exploit remote code execution vulnerability to download backdoors and midify /bin/lib files also workloads do not have resource limits leaving the cluster vulnerable to Denial of Service attacks 

In this section we will 

1. Deploy an insecure pod to see the risks 
2. Demonstrate how root privileges and writeable filesystems open doors for an attacker 
3. Then hardened using securityContext and resource constraints 


### Part 1

batman@LAPTOP-EP6J64MO:~$ kubectl get pods

NAME                                 READY   STATUS    RESTARTS   AGE
security-test-web-7fcd77666f-hrv45   1/1     Running   0          46h
security-test-web-7fcd77666f-r6mbg   1/1     Running   0          46h

Now we will get into one of the pods 

batman@LAPTOP-EP6J64MO:~$ kubectl exec -it security-test-web-7fcd77666f-hrv45 -- sh
/ # id
uid=0(root) gid=0(root) groups=0(root),1(bin),2(daemon),3(sys),4(adm),6(disk),10(wheel),11(floppy),20(dialout),26(tape),27(video)
/ # touch /etc/hacked.txt
/ # apk add curl
OK: 59.1 MiB in 71 packages
/ # ls /etc/
alpine-release        logrotate.d           protocols
apk                   modprobe.d            resolv.conf
busybox-paths.d       modules               secfixes.d
ca-certificates       modules-load.d        securetty
ca-certificates.conf  motd                  services
crontabs              mtab                  shadow
fonts                 network               shadow-
fstab                 nginx                 shells
group                 nsswitch.conf         ssl
group-                opt                   ssl1.1
hacked.txt            os-release            sysctl.conf
hostname             passwd                sysctl.d
hosts                 passwd-               terminfo
init.d                periodic              udhcpc
inittab               profile
issue                 profile.d


after entering a pod we checked our UID and notice we were root so this allowed us to dump a dummy file in etc called hack.txt 


### Part 2 

In this part I will implement a hardening technique using securityContext 
