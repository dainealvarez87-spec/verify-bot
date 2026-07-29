import discord
from discord.ext import commands
from flask import Flask, request
import requests
import threading
import asyncio


# ==========================
# CONFIG
# ==========================

TOKEN = ""

CLIENT_ID = ""

CLIENT_SECRET = ""

GUILD_ID = 

ROLE_ID = 

REDIRECT_URI = "http://localhost:5000/callback"


# ==========================
# DISCORD BOT
# ==========================

intents = discord.Intents.default()
intents.members = True


bot = commands.Bot(
    command_prefix="!",
    intents=intents
)


@bot.event
async def on_ready():
    print(f"✅ Bot online as {bot.user}")


@bot.event
async def on_disconnect():
    print("⚠️ Bot disconnected")


@bot.event
async def on_resumed():
    print("🔄 Bot reconnected")


@bot.event
async def on_error(event, *args, **kwargs):
    print(f"❌ Error: {event}")



# ==========================
# GIVE ROLE
# ==========================

async def give_role(user_id):

    guild = bot.get_guild(GUILD_ID)

    if guild is None:
        print("❌ Server not found")
        return


    try:

        member = await guild.fetch_member(int(user_id))

        role = guild.get_role(ROLE_ID)


        if role is None:
            print("❌ Role not found")
            return


        await member.add_roles(role)

        print(
            f"✅ Verified: {member}"
        )


    except Exception as e:

        print(
            "❌ Role error:",
            e
        )



# ==========================
# WEBSITE
# ==========================

app = Flask(__name__)



@app.route("/")
def home():

    oauth_url = (

        "https://discord.com/oauth2/authorize?"

        f"client_id={CLIENT_ID}"

        "&response_type=code"

        f"&redirect_uri={REDIRECT_URI}"

        "&scope=identify"

    )


    return f"""

    <html>

    <head>
    <title>Verification</title>
    </head>


    <body>

    <h1>✅ Verification</h1>

    <p>
    Click the button below to verify your Discord account.
    </p>


    <a href="{oauth_url}">

    <button style="font-size:20px;">
    Verify with Discord
    </button>

    </a>


    </body>

    </html>

    """



@app.route("/callback")
def callback():

    code = request.args.get("code")


    data = {

        "client_id": CLIENT_ID,

        "client_secret": CLIENT_SECRET,

        "grant_type": "authorization_code",

        "code": code,

        "redirect_uri": REDIRECT_URI

    }


    headers = {

        "Content-Type":
        "application/x-www-form-urlencoded"

    }


    response = requests.post(

        "https://discord.com/api/oauth2/token",

        data=data,

        headers=headers

    )


    token = response.json()


    if "access_token" not in token:

        return "OAuth Error"



    access_token = token["access_token"]



    user = requests.get(

        "https://discord.com/api/users/@me",

        headers={

            "Authorization":
            f"Bearer {access_token}"

        }

    ).json()



    user_id = user["id"]



    asyncio.run_coroutine_threadsafe(

        give_role(user_id),

        bot.loop

    )


    return """

    <html>

    <body>

    <h1>✅ Verified</h1>

    <p>
    Your Discord account has been verified successfully.
    </p>

    <p>
    You can return to Discord now.
    </p>


    </body>

    </html>

    """



def run_web():

    app.run(

        host="0.0.0.0",

        port=5000

    )



# Start website
threading.Thread(
    target=run_web,
    daemon=True
).start()



# Start bot
bot.run(TOKEN)
