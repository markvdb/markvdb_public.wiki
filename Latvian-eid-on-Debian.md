## executive summary
The official Latvian eid software won't work with Debian. It's picky about openSSL versions.

We'll create an Ubuntu 26.04 LTS container with Firefox and the official Ubuntu 26.04 .deb package. This we'll hook up to the host system's usb eid reader hardware.

## on the host
- Install container tooling:
<pre>sudo apt install -y distrobox podman</pre>

- Install basic eid tooling:
<pre>sudo apt install -y libpcsclite1 pcsc-tools opensc libnss3-tools</pre>

- Create a Ubuntu 26.04 LTS container:
<pre>
distrobox create --name eparaksts --image ubuntu:26.04 --additional-flags "--volume /run/pcscd:/run/pcscd"
</pre>

- Enter the Ubuntu 26.04 LTS container
<pre>distrobox enter eparaksts</pre>

## in the container
- Install basic eid tooling:
<pre>
sudo apt update
sudo apt install -y libpcsclite1 pcsc-tools opensc libnss3-tools</pre>

- Install eparaksts software:
<pre>
wget -qO- https://www.eparaksts.lv/files/ep3updates/debian/eparaksts-apt-public.asc | sudo gpg --dearmor -o /usr/share/keyrings/eparaksts-apt-keyring.gpg

sudo rm -f /etc/apt/sources.list.d/eparaksts.list
sudo bash -c 'cat > /etc/apt/sources.list.d/eparaksts.sources <<EOF
Types: deb
URIs: https://www.eparaksts.lv/files/ep3updates/debian
Suites: resolute
Components: eparaksts
Architectures: amd64
Signed-By: /usr/share/keyrings/eparaksts-apt-keyring.gpg
EOF'

sudo apt update && sudo apt install eparakstitajs3 latvia-eid-middleware eparaksts-token-signing
</pre>

- Install Firefox extended service release:
<pre>
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://packages.mozilla.org/apt/repo-signing-key.gpg | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" | sudo tee /etc/apt/sources.list.d/mozilla.list > /dev/null
printf "Package: *\nPin: origin packages.mozilla.org\nPin-Priority: 1000\n" | sudo tee /etc/apt/preferences.d/mozilla
sudo apt update && sudo apt install -y firefox-esr
</pre>

- You don't want to mess up your host's Firefox profile, so create a custom Firefox profile for the eparaksts container:
<pre>
mkdir -p ~/.firefox-eparaksts
</pre>

- Now let's explicitly tell Firefox to load the Latvian eID library:
<pre>
modutil -dbdir "sql:$HOME/.firefox-eparaksts" -add "Latvia eID" -libfile /opt/latvia-eid/lib/eidlv-pkcs11.so -force
</pre>

- Exit the container:
<pre>
exit
</pre>

## back on the host
- Test run the custom Firefox setup. Note the PCSCLITE_CSOCK_NAME environment variable. This is needed for container host-guest communication!

<pre>
distrobox enter eparaksts -- env PCSCLITE_CSOCK_NAME=/run/pcscd/pcscd.comm firefox-esr --no-remote --profile ~/.firefox-eparaksts
</pre>

This command should yield a separate Firefox ESR instance with the plugin active. Verify by visiting https://eparaksts.lv and trying to login with your eid. Note that you might have to try twice or thrice. It's a bit finicky sometimes!

- Let's create a starter for this custom Firefox-with-Latvian-eID and for the Eparakstītājs 3 signing application:
<pre>
mkdir -p ~/.local/share/applications
cat << 'EOF' > ~/.local/share/applications/eid.desktop
[Desktop Entry]
Name=eid
Comment=Firefox ESR with Latvian eID support
Exec=sh -c "distrobox enter eparaksts -- env PCSCLITE_CSOCK_NAME=/run/pcscd/pcscd.comm firefox-esr --no-remote --profile \\$HOME/.firefox-eparaksts"
Icon=firefox-esr
Terminal=false
Type=Application
Categories=Network;WebBrowser;
StartupWMClass=firefox-esr
EOF
desktop-file-validate ~/.local/share/applications/eid.desktop
update-desktop-database ~/.local/share/applications/

cat << 'EOF' > ~/.local/share/applications/eparakstitajs.desktop
[Desktop Entry]
Name=eparakstitajs3
Comment=Eparakstītājs 3 - Latvian eID signing application
Exec=sh -c "distrobox enter eparaksts -- env PCSCLITE_CSOCK_NAME=/run/pcscd/pcscd.comm eparakstitajs3"
Terminal=false
Type=Application
EOF
desktop-file-validate ~/.local/share/applications/eparakstitajs.desktop
update-desktop-database ~/.local/share/applications/
</pre>