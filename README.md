# Cloudy

An Ansible playbook that provisions a small AWS environment and deploys a Docker Compose application on it (WordPress, MariaDB and nginx). It follows the 42 school *Cloud-1* subject.

## What it does

1. Creates a VPC, a public subnet, an internet gateway and a route table.
2. Creates a security group: SSH only from the IP you provide, HTTP (80) from anywhere.
3. Launches one `t2.micro` EC2 instance (Amazon Linux 2, `us-east-1`) in that subnet.
4. Installs Docker and Docker Compose on it, copies the `inception/` folder and runs `docker-compose up -d`.

The application (`inception/`) is three containers on one network:

| Service | Image | Role |
| --- | --- | --- |
| `nginx` | built from `nginx.dockerfile` (`nginx:alpine-slim`) | Serves the site and forwards PHP to WordPress |
| `wordpress` | `wordpress:fpm-alpine` | WordPress with PHP-FPM |
| `database` | `mariadb:lts` | MariaDB, with a named volume |

## Requirements

- Ansible, with `boto3`, and the AWS collection: `ansible-galaxy collection install amazon.aws`
- An AWS account, credentials in `~/.aws/credentials`, and an EC2 key pair (`.pem` file)

## Usage

1. Create the application settings from the example (the real `.env` is git-ignored):

   ```bash
   cp inception/.env.example inception/.env   # then set your own passwords
   ```

2. Check the variables at the top of `cloud1_playbook.yaml`: `key_name`, `private_key_path`, `region`, `ami_id`, and `docker_compose_dir` (the path of the `inception/` folder on your machine).

3. Run the playbook. SSH access is restricted to your public IP, and the playbook refuses to run without it:

   ```bash
   ansible-playbook cloud1_playbook.yaml -e ssh_allowed_cidr="$(curl -s https://checkip.amazonaws.com)/32"
   ```

4. The playbook prints the public IP of the instance. Open it in a browser to finish the WordPress setup.

## Notes

- There is no teardown step. Terminate the instance and delete the VPC resources in AWS when you are done, to avoid charges.
- The AMI id is specific to `us-east-1` and Amazon Linux 2.

## Credits

The initial `inception/` Docker Compose stack was contributed by `jchakir`. See the commit history.
