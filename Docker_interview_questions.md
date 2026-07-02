DOCKER question
   Q. Your Docker container is continuously restarting. How will you troubleshoot it?
    A.  First, I'll check the container status.
            docker ps -a

        Check exit code
            docker inspect <container_id>

        View logs
            docker logs <container_id>

        If required
            docker logs -f <container_id>

        Check whether
            Application crashed
            Wrong environment variables
            Missing files
            Database connection failed
            Port conflict
            Memory issue

        If restart policy is enabled
            docker inspect <container> | grep RestartPolicy
        Then fix the issue and restart the container.

    Q. Container cannot connect to Database
    A. Check if database container is running
            docker ps

        Check network
            docker network ls

        Inspect network
            docker network inspect mynetwork

        Verify both containers are attached.
        Login into application container
            docker exec -it app bash

        Test connectivity
            ping mysql
            or
            telnet mysql 3306
            or
            nc -zv mysql 3306

        Check
            DB hostname
            Username
            Password
            Firewall
            Docker network