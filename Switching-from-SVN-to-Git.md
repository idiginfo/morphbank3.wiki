### To convert and update your local svn version of morphbank ###
1. Make sure you update your current local svn copy to the Sourceforge svn.
2. Clone the repo from GitHub to a temp directory: 

        ```apache
        git clone https://github.com/idiginfo/morphbank3.git /morphbank3-git
        ```
        
3. Copy .git directory from the temp to your local morphbank directory: 

        ```apache
        cp -R /morphbank3-git/.git /data/mb32/
        ```
        
4. Delete .svn directory from your local morphbank: 

        ```apache
        rm -R /morphbank/.svn
        ```
        
5. If you don't have any local changes, there shouldn't be any differences now with the Git repo.
