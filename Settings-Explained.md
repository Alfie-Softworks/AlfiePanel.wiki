<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AlfiePanel – Settings Explained</h1><p>This page explains what each setting in <strong>AlfiePanel’s Settings module</strong> does and how changing it affects the panel.</p><p>If you’re editing this file, you’re already in the right place — just don’t randomly change values without knowing what they do.</p><hr><h2>Basic Settings</h2><h3><code inline="">Settings.Prefix</code></h3><pre><code>Settings.Prefix = ";"
</code></pre><p>The prefix used for all commands.</p><p>Example:</p><ul><li><p><code inline="">;kick</code></p></li><li><p><code inline="">;ban</code></p></li><li><p><code inline="">;test</code></p></li></ul><p>You can change this to something else (like <code inline="">!</code> or <code inline="">:</code>), but <strong>every command will use it</strong>.</p><hr><h2>Chat &amp; Rate Limiting</h2><p>These settings stop admins (or scripts) from spamming commands and notices.</p><h3><code inline="">Settings.ChatRateLimitSeconds</code></h3><pre><code>Settings.ChatRateLimitSeconds = 0.75
</code></pre><p>Minimum time (in seconds) between command messages from the same player.</p><p>If someone tries to run commands too fast, AlfiePanel will ignore them.</p><hr><h3><code inline="">Settings.NoticeRateLimitSeconds</code></h3><pre><code>Settings.NoticeRateLimitSeconds = 2
</code></pre><p>Limits how often admin <strong>notices / UI messages</strong> can be sent.</p><p>Prevents UI spam when commands fail or loop.</p><hr><h3><code inline="">Settings.ChatBurstWindowSeconds</code></h3><pre><code>Settings.ChatBurstWindowSeconds = 3
</code></pre><p>Time window used for burst detection.</p><p>Used together with <code inline="">ChatBurstLimitCount</code>.</p><hr><h3><code inline="">Settings.ChatBurstLimitCount</code></h3><pre><code>Settings.ChatBurstLimitCount = 2
</code></pre><p>How many commands a player can send within the burst window.</p><p>With the defaults:</p><ul><li><p>2 commands allowed</p></li><li><p>within 3 seconds</p></li><li><p>anything after that gets blocked</p></li></ul><hr><h2>Rank System</h2><p>Ranks control <strong>who can run which commands</strong>.</p><h3><code inline="">Settings.Ranks</code></h3><pre><code>Settings.Ranks = {
	{5, "DogeMaster", {0}},
	{4, "DogeAdmin", {0}},
	{3, "Admin", {0}},
	{2, "Moderator", {"", 0}},
	{1, "VIP", {"", 0}},
	{0, "NonAdmin"},
}
</code></pre><p>Each entry is:</p><pre><code>{ RankNumber, RankName, OptionalExtraData }
</code></pre><p>Higher number = more power.</p><h3>Default Meaning</h3>
Rank | Name | Notes
-- | -- | --
5 | DogeMaster | Full control
4 | DogeAdmin | High-level admin
3 | Admin | Standard admin
2 | Moderator | Limited moderation
1 | VIP | Special permissions
0 | NonAdmin | Normal player

<p>Commands compare <strong>rank numbers</strong>, not names.</p><p>If a command requires <code inline="">Rank = 3</code>, anyone with rank <strong>3 or higher</strong> can use it (unless <code inline="">RankLock</code> is enabled).</p><hr><h2>Rank Data Storage</h2><p>These settings control how <strong>permanent ranks</strong> are saved.</p><h3><code inline="">Settings.RankDataStoreName</code></h3><pre><code>Settings.RankDataStoreName = "AlfiePermRanks"
</code></pre><p>Name of the DataStore used to save permanent ranks.</p><p>Change this <strong>only if you know what you’re doing</strong>, or you’ll lose stored ranks.</p><hr><h3><code inline="">Settings.RankIndexKey</code></h3><pre><code>Settings.RankIndexKey = "PermRankUsers"
</code></pre><p>The key inside the DataStore where rank data is stored.</p><hr><h3><code inline="">Settings.PermRanksIndex</code></h3><pre><code>Settings.PermRanksIndex = Settings.PermRanksIndex or {}
</code></pre><p>In-memory cache of permanent rank assignments.</p><p>This is populated at runtime and refreshed from the DataStore.</p><hr><h2>Ban System</h2><p>These settings control bans and ban persistence.</p><h3><code inline="">Settings.BanDataStoreName</code></h3><pre><code>Settings.BanDataStoreName = "AlfieBans"
</code></pre><p>The DataStore used to store banned users.</p><p>Changing this will <strong>reset all bans</strong> unless you migrate data.</p><hr><h3><code inline="">Settings.BanIndexKey</code></h3><pre><code>Settings.BanIndexKey = "BannedUsers"
</code></pre><p>The key inside the ban DataStore where ban entries are saved.</p><hr><h3><code inline="">Settings.BanIndexRefreshSeconds</code></h3><pre><code>Settings.BanIndexRefreshSeconds = 10
</code></pre><p>How often AlfiePanel refreshes the ban list from the DataStore.</p><p>Lower values = more up-to-date bans, but more DataStore usage.</p><hr><h3><code inline="">Settings.BannedUsers</code></h3><pre><code>Settings.BannedUsers = Settings.BannedUsers or {}
</code></pre><p>In-memory table of currently banned users.</p><p>Used for fast ban checks when players join.</p><hr><h2>Important Notes</h2><ul><li><p>Ranks and bans are <strong>cached in memory</strong></p></li><li><p>DataStores are used for persistence</p></li><li><p>Lowering rate limits too much can cause spam issues</p></li><li><p>Changing DataStore names will break existing data</p></li></ul><hr><h2>Recommended Defaults</h2><p>Unless you have a reason to change them, the defaults you’re using are sane and safe.</p><p>Most servers won’t need to touch anything except:</p><ul><li><p><code inline="">Prefix</code></p></li><li><p><code inline="">Ranks</code></p></li></ul><hr><p>If you understand this file, you understand how AlfiePanel decides <strong>who can do what, and how often</strong>.</p></body></html><!--EndFragment-->
</body>
</html>