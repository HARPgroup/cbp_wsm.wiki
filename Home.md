Welcome to the hspf wiki!
# Using compile_all.csh
## Ubuntu
* Initial compile log with lotsa errors [compile_all.log.1](compile_all.log.1)
* A useful way to compile is to use "nohup" which captures a log of the compile messages for tracking errors.
* * nohup ./compile_all.csh &
* Many are easy fixes, adding decimal points to function calls that require a float not integer
Ex:
<pre>
Error: ‘a2’ argument of ‘max’ intrinsic at (1) must be REAL(4)
randomeffect.f:98:68:

                 DailyIndEff(j,nb,nBmp) = min(DailyIndEff(j,nb,nBmp),1)
</pre>
Is fixed by:
<pre>
diff --git a/etm/make_binary_transfer_coeffs/randomeffect.f b/etm/make_binary_transfer_coeffs/randomeffect.f
index 2556bb4..58ebe7c 100755
--- a/etm/make_binary_transfer_coeffs/randomeffect.f
+++ b/etm/make_binary_transfer_coeffs/randomeffect.f
@@ -94,7 +94,7 @@
             end do
             if (BmpEffDistParm(nBmp,nb,indHG,l,2).eq.1) then
               do j = 1,ndays
-                DailyIndEff(j,nb,nBmp) = max(DailyIndEff(j,nb,nBmp),0)
+                DailyIndEff(j,nb,nBmp) = max(DailyIndEff(j,nb,nBmp),0.0)
                 DailyIndEff(j,nb,nBmp) = min(DailyIndEff(j,nb,nBmp),1)
               end do
             end if

</pre>
# Compilers for hspf
## RHEL
* CBP is using AWS version of Red Hat Enterprise Linux Server release 5.11 (Tikanga) 
** Supposed to be runnign flawlessly, with f77
## Ubuntu
### 16.04
<pre>
apt install gcc
# replaces yum gcc-c++
apt install build-essential
apt install flex
# g77 does not exist but seems to come in with one of the above steps?
</pre>

## CentOS
### 5x
<pre>
 sudo yum install compat-gcc-34-g77 
</pre>