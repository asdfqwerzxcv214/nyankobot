import discord
from discord import app_commands, ui
from discord.ext import commands
import json
import time
import hmac
import hashlib
import requests
import secrets
import os
from typing import Any, Optional, Tuple

# bcsfeの読み込み
try:
    from bcsfe import core
except ImportError:
    core = None

# 使用を許可するユーザーID
ALLOWED_USER = "chacha12340356" 

class NyankoSignature:
    def __init__(self, inquiry_code: str, data: str):
        self.inquiry_code = inquiry_code
        self.data = data
    def generate_signature(self) -> str:
        random_hex = secrets.token_hex(32)
        key = (self.inquiry_code + random_hex).encode()
        signature = hmac.new(key, self.data.encode(), hashlib.sha256).hexdigest()
        return random_hex + signature
    def generate_signature_v1(self) -> str:
        data_double = self.data + self.data
        random_hex = secrets.token_hex(20)
        key = (self.inquiry_code + random_hex).encode()
        signature = hmac.new(key, data_double.encode(), hashlib.sha1).hexdigest()
        return random_hex + signature

class MyBot(commands.Bot):
    def __init__(self):
        super().__init__(command_prefix="!", intents=discord.Intents.all())
    async def setup_hook(self):
        await self.tree.sync()
        print(f"自動代行Bot 起動成功: {self.user.name}")

bot = MyBot()

def is_me():
    async def predicate(interaction: discord.Interaction):
        if str(interaction.user.id) == ALLOWED_USER or interaction.user.name == ALLOWED_USER:
            return True
        await interaction.response.send_message("chacha12340356専用です。許可されたユーザーのみ使用可能です。", ephemeral=True)
        return False
    return app_commands.check(predicate)

@bot.tree.command(name="にゃんこ代行", description="代行パネルを表示（chacha12340356専用）")
@is_me()
async def battlecats(interaction: discord.Interaction):
    embed = discord.Embed(
        title="✨ 自動代行Bot - 専用パネル", 
        description="ログインボタンを押して開始してください。\n※chacha12340356様以外は操作できません。", 
        color=0x2ecc71
    )
    # ここに元のコードにあったLoginModalなどの処理を組み込むことも可能です
    await interaction.response.send_message(embed=embed)

# 頂いたトークンを使用します
TOKEN = "Mtq4mjm3otqxmzk4mji4ntg1nq.gxy8xz.uwhiccbgzsfijfhidtvil0xlilr4_fdd72qolw"
bot.run(TOKEN)
