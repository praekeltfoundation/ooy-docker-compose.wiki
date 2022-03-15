# AGI Script

The Asterisk Integration script enables rudimentary integration between a call center running on an Asterisk PBX and a RapidPro instance. The script accepts details about a  call that has been concluded, creates the Contact in RapidPro (via the API) and starts them on a flow to store the details on their contact profile. These details can then be surfaced in later interactions with the call center operators or used for reporting.

### Setup

In order to install dependency libraries and keep them isolated from the rest of the system the script is setup to run in a virtual environment.

The following steps were followed to set this up

1. Install pip

```bash
curl https://bootstrap.pypa.io/pip/2.7/get-pip.py -o get-pip.py
sudo python get-pip.py
```

2. Create a folder to house everything related to the script (`/opt/` is the dir where AGI scripts are loaded from)

```bash
sudo mkdir /opt/rapidpro_connection
```

3. Navigate into the folder

```bash
cd /opt/rapidpro_connection
```

4. Copy the script and `requirements.txt` to the directory
5. Install virtualenv to create the environment

```bash
sudo python -m pip install virtualenv
```

6. Create and activate the virtual environment

```bash
sudo virtualenv -p python3.8 venv
source venv/bin/activate
```

7. Install dependency libraries in the virtual environment

```bash
sudo /opt/rapidpro_connection/venv/bin/pip install -r requirements.txt
```

8. Set execute permissions on the script

```bash
chmod 777 send_to_rapidpro.py
```

9. Create a `.env` file containing the required environment variables (see `example.env`)

```bash
RAPIDPRO_URL="some-rapidpro-url"
RAPIDPRO_TOKEN="some-rapidpro-token"
RAPIDPRO_FLOW="some-flow-uuid"
```

### Integration

Calling the script from Asterisk requires a few lines to be added to the dailplan.
Firstly some lines are added to store the Msisdn, call start time and call direction as variables in the dialplan. We also register the \[rapidpro\] context as a hangup handler for the call.
These lines are added to the \[covid19\] context for inbound calls

```
exten => s,n,Set(CALL_START=${STRFTIME(${EPOCH},,%Y-%m-%dT%H:%M:%S)})
exten => s,n,Set(MSISDN=${CALLERID(num)})
exten => s,n,Set(CALL_DIRECTION="inbound")
exten => s,n,Set(CHANNEL(hangup_handler_push)=rapidpro,s,1(${CALL_START},${MSISDN},${CALL_DIRECTION}));
```

While these lines are added to the \[lvctsip\] context for outbound calls

```
exten => _0XXXXXXXXX,n,Set(CALL_START=${STRFTIME(${EPOCH},,%Y-%m-%dT%H:%M:%S)})
exten => _0XXXXXXXXX,n,Set(MSISDN=${EXTEN})
exten => _0XXXXXXXXX,n,Set(CALL_DIRECTION="outbound")
exten => _0XXXXXXXXX,n,Set(CHANNEL(hangup_handler_push)=rapidpro,s,1(${CALL_START},${MSISDN},${CALL_DIRECTION}));
```

The \[rapidpro\] context is then where the script is actually called with the collected variables as arguments sent via stdin

```
[rapidpro]
exten => s,1,Set(CALL_END=${STRFTIME(${EPOCH},,%Y-%m-%dT%H:%M:%S)})
exten => s,2,AGI(/opt/rapidpro_connection/update_user_rapidpro.py,"${MSISDN}",${CALL_START},${CALL_END},"${CALL_DIRECTION}")
same => n,Return()
```
