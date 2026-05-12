.. _install-software:

Install Software
================

Open OnDemand uses these packages, among many others.

- Apache HTTP Server 2.4
- Ruby 3.3 with :command:`rake`, :command:`bundler`, and development
  libraries
- NodeJs 22

.. note::

   This tutorial is run from the perspective of an account that has
   :command:`sudo` access but is not root.

.. warning::

   Be sure to check :ref:`Supported Operating Systems and Architectures <os-support>` before proceeding with install to verify
   you are on a supported operating system and architecture.

..  warning::

  If you are an administrator responsible for Open OnDemand, you are now an administrator of
  Apache Httpd as well.  As such, you should get comfortable with it as from time to time you will
  have to troubleshoot it.

1. Enable Dependencies
----------------------

.. tabs::

   .. tab:: RockyLinux/Alma Linux 8

      .. code-block:: sh

         sudo dnf config-manager --set-enabled powertools
         sudo dnf install epel-release
         sudo dnf module enable ruby:3.3 nodejs:22

   .. tab:: RockyLinux/Alma Linux 9

      .. code-block:: sh

         sudo dnf config-manager --set-enabled crb
         sudo dnf install epel-release
         sudo dnf module enable ruby:3.3 nodejs:22

   .. tab:: RockyLinux/Alma Linux 10

      .. code-block:: sh

         sudo dnf config-manager --set-enabled crb
         sudo dnf install epel-release

   .. tab:: RHEL 8

      .. code-block:: sh

         sudo dnf install epel-release
         sudo dnf module enable ruby:3.3 nodejs:22
         sudo subscription-manager repos --enable codeready-builder-for-rhel-8-x86_64-rpms


   .. tab:: RHEL 9

      .. code-block:: sh

         sudo dnf install epel-release
         sudo dnf module enable ruby:3.3 nodejs:22
         sudo subscription-manager repos --enable codeready-builder-for-rhel-9-x86_64-rpms

   .. tab:: RHEL 10

      .. code-block:: sh

         sudo dnf install epel-release
         sudo subscription-manager repos --enable codeready-builder-for-rhel-10-x86_64-rpms

2. Add repository
-----------------

   .. tabs::

      .. tab:: RedHat/Rocky Linux/AlmaLinux 8

         .. code-block:: sh

            sudo rpm --import https://yum.osc.edu/ondemand/RPM-GPG-KEY-ondemand
            sudo dnf install https://yum.osc.edu/ondemand/{{ ondemand_version }}/ondemand-release-web-{{ ondemand_version }}-1.el8.noarch.rpm

      .. tab:: RedHat/Rocky Linux/AlmaLinux 9

         .. code-block:: sh

            sudo rpm --import https://yum.osc.edu/ondemand/RPM-GPG-KEY-ondemand-SHA512
            sudo dnf install https://yum.osc.edu/ondemand/{{ ondemand_version }}/ondemand-release-web-{{ ondemand_version }}-1.el9.noarch.rpm

      .. tab:: RedHat/Rocky Linux/AlmaLinux 10

         .. code-block:: sh

            sudo rpm --import https://yum.osc.edu/ondemand/RPM-GPG-KEY-ondemand-SHA512
            sudo dnf install https://yum.osc.edu/ondemand/{{ ondemand_version }}/ondemand-release-web-{{ ondemand_version }}-1.el10.noarch.rpm

      .. tab:: Ubuntu 24.04

         .. code-block:: sh

            sudo apt install apt-transport-https ca-certificates
            wget -O /tmp/ondemand-release-web_{{ ondemand_version }}.0-noble_all.deb https://apt.osc.edu/ondemand/{{ ondemand_version }}/ondemand-release-web_{{ ondemand_version }}.0-noble_all.deb
            sudo apt install /tmp/ondemand-release-web_{{ ondemand_version }}.0-noble_all.deb
            sudo apt update

      .. tab:: Ubuntu 26.04

         .. code-block:: sh

            sudo apt install apt-transport-https ca-certificates
            wget -O /tmp/ondemand-release-web_{{ ondemand_version }}.0-resolute_all.deb https://apt.osc.edu/ondemand/{{ ondemand_version }}/ondemand-release-web_{{ ondemand_version }}.0-resolute_all.deb
            sudo apt install /tmp/ondemand-release-web_{{ ondemand_version }}.0-resolute_all.deb
            sudo apt update

      .. tab:: Debian 12

         .. code-block:: sh

            sudo apt install apt-transport-https ca-certificates
            wget -O /tmp/ondemand-release-web_{{ ondemand_version }}.0-bookworm_all.deb https://apt.osc.edu/ondemand/{{ ondemand_version }}/ondemand-release-web_{{ ondemand_version }}.0-bookworm_all.deb
            sudo apt install /tmp/ondemand-release-web_{{ ondemand_version }}.0-bookworm_all.deb
            sudo apt update

      .. tab:: Debian 13

         .. code-block:: sh

            sudo apt install apt-transport-https ca-certificates
            wget -O /tmp/ondemand-release-web_{{ ondemand_version }}.0-trixie_all.deb https://apt.osc.edu/ondemand/{{ ondemand_version }}/ondemand-release-web_{{ ondemand_version }}.0-trixie_all.deb
            sudo apt install /tmp/ondemand-release-web_{{ ondemand_version }}.0-trixie_all.deb
            sudo apt update

      .. tab:: Amazon Linux 2023

         .. code-block:: sh

            sudo rpm --import https://yum.osc.edu/ondemand/RPM-GPG-KEY-ondemand-SHA512
            sudo dnf install https://yum.osc.edu/ondemand/{{ ondemand_version }}/ondemand-release-web-{{ ondemand_version }}-1.amzn2023.noarch.rpm

3. Enable early-access (Subscribers only)
-----------------------------------------

..  warning::

   The ``username`` and ``password`` will be provided by the OnDemand team.

.. tabs::

   .. tab:: RedHat/Rocky Linux/AlmaLinux/Amazon Linux

      .. code-block:: sh

         sudo sed -i 's|/{{ ondemand_version }}/|/early-access/{{ ondemand_version }}/|g' /etc/yum.repos.d/ondemand-web.repo
         sudo dnf config-manager --setopt=ondemand-web.username=<username> \
               --setopt=ondemand-web.password=<password> --save

   .. tab:: Ubuntu/Debian

      .. code-block:: sh

         sudo sed -i 's|/{{ ondemand_version }}/|/early-access/{{ ondemand_version }}/|g' /etc/apt/sources.list.d/ondemand-web.list
         sudo tee /etc/apt/auth.conf.d/ondemand-web.conf <<EOF
         machine apt.osc.edu
         login <username>
         password <password>
         EOF
         sudo apt update

4. Install
----------

   .. tabs::

      .. tab:: RedHat/Rocky Linux/AlmaLinux/Amazon Linux

         .. code-block:: sh

            sudo dnf install ondemand

      .. tab:: Ubuntu/Debian

         .. code-block:: sh

            sudo apt install ondemand

5. Install optional packages
----------------------------

   .. note::

      In order to utilize rclone, the necessary package must be installed.

   .. tabs::

      .. tab:: RHEL/Rocky/AlmaLinux

         .. code-block:: sh

          sudo dnf install rclone

      .. tab:: Ubuntu & Debian

         .. code-block:: sh

          sudo apt install rclone

6. Start services
-----------------

   .. tabs::

      .. tab:: RHEL/Rocky/AlmaLinux/Amazon Linux

         .. code-block:: sh

          sudo systemctl start httpd
          sudo systemctl enable httpd

      .. tab:: Ubuntu/Debian

         .. code-block:: sh

          sudo systemctl start apache2
          sudo systemctl enable apache2

7. Verify installation
----------------------

Now that Open OnDemand is installed and Apache is running, it should be serving
a public page telling you to come back here and setup authentication.

If this is the case - then you need to :ref:`add authentication <authentication>`.
The installation will not move forward without adding authentication.

After adding authentication, but before actually testing that it works, you should
:ref:`secure your Apache <add-ssl>`. This way you never send credentials over plain HTTP.

You may also want to :ref:`enable SELinux <modify-system-security>`.

If you're seeing the default Apache page (Ubuntu & Debian users will) you will have to :ref:`debug virtualhosts <show-virtualhosts>`
and likely :ref:`configure a servername <ood-portal-generator-servername>`.

Building From Source
--------------------

Detailed instructions for building from source are not provided here.

If you're interested in building from source, review the packaging specs and
rules for more information about what is involved.

- https://github.com/OSC/ondemand/tree/master/packaging

If you'd like a package built for a system that we don't currently support, feel free to open a ticket!

- https://github.com/OSC/ondemand/issues/new?template=feature-request.md

.. _ohio supercomputer center: https://www.osc.edu/
