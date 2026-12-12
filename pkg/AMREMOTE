ADP1
id=AMREMOTE
name=Remote Access
version=1.0.0
author=Am-Droid
icon=9
desc=Run shell commands on the host PC over UDP (needs tools/remote-server.py)
perms=framebuffer,input,network
requires=amdroid1+
entry=MAIN.FAS
sha256=ce3252931dbc113db50ca76ed9b408907bbd3d503767190740ee1ef8a860cf64
%%FILE ICON 138 1e5537b171cf4c41e10b342e39d825d4cb7bf3d9ef6f0014b320b6d18e2abfff
b 180 250 820 720 90
b 235 305 765 665 55 1b2836
l 255 455 350 545 38
l 350 545 255 635 38
l 430 580 590 580 34
d 660 580 34
d 760 580 34

%%FILE MAIN.FAS 4477 2fce836eefa50ccf71ca43ad9f3ad00fe0f2a1ac9091c576f233febfa6391529
# AmRemote - remote access for Am-Droid, written in Fuss.
# Connects over UDP to the AmRemote server on another machine
# (tools/remote-server.py) and runs shell commands there, showing the output.
# Click a box to type in it; Enter finishes editing a box. The back arrow
# (or Esc outside a text box) leaves.

LPORT = 48222

# digits only, or 0 (num() is fatal on a non-number, so parse by hand)
fn port_of(s) {
    n = 0
    i = 0
    while i < len(s) {
        c = char_code_at(s, i)
        if c < 48 or c > 57 { ret 0 }
        n = n * 10 + (c - 48)
        i = i + 1
    }
    ret n
}

fn addlog(lines, s) {
    push(lines, s)
    if len(lines) > 240 {
        kept = []
        i = len(lines) - 120
        while i < len(lines) {
            push(kept, lines[i])
            i = i + 1
        }
        ret kept
    }
    ret lines
}

fn has_prefix(s, p) {
    if len(s) < len(p) { ret false }
    ret substr(s, 0, len(p)) == p
}

hostip = "10.0.2.2"
porttxt = "48221"
code = ""
cmd = ""
last_sent = ""
status = "Not connected"
connected = 0
bound = 0
sel = 0
loglines = ["AmRemote ready.", "On the host PC run:  python3 tools/remote-server.py"]
none = 0 - 1
running = true

while running {
    ui_begin()
    if ui_appbar("Remote Access") == 1 { running = false }

    # anything the server sends lands in the log
    m = net_recv()
    while m != "" {
        if net_from_ip() == hostip {
            if has_prefix(m, "WELCOME") {
                connected = 1
                status = "Connected to " + hostip
            } else if has_prefix(m, "AUTHFAIL") {
                status = "Server said: " + m
            }
            loglines = addlog(loglines, m)
        }
        m = net_recv()
    }

    ui_section("Connection")
    me = net_myip()
    if me == "" { me = "(no network)" }
    ui_label("This device: " + me)
    ui_label("Host computer")
    hostip = ui_textfield("host", hostip)
    ui_label("Port")
    porttxt = ui_textfield("port", porttxt)
    ui_label("Access code (blank if the server has none)")
    code = ui_textfield("code", code)
    ui_row()
    if ui_button("Connect") {
        p = port_of(porttxt)
        if p < 1 or p > 65535 {
            status = "Not a valid port"
        } else if net_open(LPORT) == 0 {
            status = "No network - check the cable or Wi-Fi"
        } else {
            bound = 1
            connected = 0
            status = "Contacting " + hostip + ":" + porttxt + "..."
            hello = "HELLO"
            if code != "" { hello = "HELLO " + code }
            if net_send(hostip, p, hello) {
                loglines = addlog(loglines, "> " + hello + "  ->  " + hostip + ":" + porttxt)
            } else {
                status = "Bad host address"
            }
        }
    }
    if ui_button("Disconnect", 1) {
        if bound { net_send(hostip, port_of(porttxt), "BYE") }
        net_close()
        bound = 0
        connected = 0
        status = "Not connected"
        loglines = addlog(loglines, "> disconnected")
    }
    ui_end()
    ui_label(status)

    ui_section("Command")
    cmd = ui_textfield("cmd", cmd)
    ui_row()
    if ui_button("Run command") {
        if cmd == "" {
            status = "Type a command first"
        } else if not connected {
            status = "Not connected - press Connect first"
        } else if cmd == last_sent {
            status = "That command was just sent - edit it to run it again"
        } else if net_send(hostip, port_of(porttxt), "RUN " + cmd) {
            loglines = addlog(loglines, "> " + cmd)
            last_sent = cmd
            status = "Running..."
        } else {
            status = "Send failed"
        }
    }
    ui_end()

    ui_section("Output")
    if len(loglines) > 0 { sel = len(loglines) - 1 }
    sel = ui_list("log", loglines, sel, 200)

    ui_end()
    fb_present()

    # keys this frame: Esc leaves; Enter outside a text box runs the command
    if not ui_editing() {
        k = poll_key()
        while k != none {
            if k == 27 { running = false }
            if (k == 10 or k == 13) and cmd != "" and cmd != last_sent and connected {
                if net_send(hostip, port_of(porttxt), "RUN " + cmd) {
                    loglines = addlog(loglines, "> " + cmd)
                    last_sent = cmd
                    status = "Running..."
                    cmd = ""
                }
            }
            k = poll_key()
        }
    }
    sleep_ms(16)
}
net_close()

%%END
