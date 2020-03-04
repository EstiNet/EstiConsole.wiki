~~~~
[Unit]
Description=EstiConsole

[Service]
WorkingDirectory=/home/estinet/EstiConsole # Where the home directory of the binary and its files is located
User=estinet # Username to run the binary with

Restart=always
ExecStart=/home/estinet/EstiConsole/esticonsole
ExecStop=/home/estinet/EstiConsole/esticli -masterkey /home/estinet/EstiConsole/masterkey.key instancestop

[Install]
WantedBy=multi-user.target
~~~~