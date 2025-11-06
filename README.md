# NakMuay-linux-wifi-
sudo nmcli -t -f connection.id,802-11-wireless.ssid,802-11-wireless-security.psk connection show | while IFS: read -r conn ssid psk; do [ -z "$ssid" ] && ssid="$conn"; printf 'SSID: %s\nPassword: %s\n\n' "$ssid" "${psk:-<nenhuma>}"; done
