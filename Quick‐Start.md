<html><body>
<!--StartFragment--><div class="markdown-fenced-code-root"><div data-testid="code-block" class="border-default bg-card rounded-xl border"><div data-testid="markdown-preview" class="px-4 pb-4"><div dir="auto" class="markdown-container-style"><h1>Quick start</h1><p>A new install of the Rust 2.x line (branch <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm" data-testid="code-block">rust</code>). Coming from 1.x? See Upgrade from 1.x instead.</p><h2>1. Run the container</h2><div class="markdown-fenced-code-root"><div data-testid="code-block" data-exclude-copy="true"><div class="border-default relative bg-card text-default rounded-xl border"><div class="overflow-x-auto px-4 [&amp;_pre]:!m-0 [&amp;_pre]:!p-0 [&amp;_pre]:!rounded-none [&amp;_pre]:!border-0 [&amp;_pre]:!bg-transparent [&amp;_*]:![font-size:inherit] dark:[&amp;_.shiki]:![color:var(--shiki-dark)] dark:[&amp;_.shiki_span]:![color:var(--shiki-dark)] pb-4 text-sm !overflow-x-hidden wrap-anywhere [&amp;_code]:![white-space:break-spaces] [&amp;_pre]:![white-space:break-spaces]"><div><pre class="shiki shiki-themes mistral-sunset-light mistral-sunset-dark" style="background-color: rgb(255, 255, 255); --shiki-dark-bg: #222225; color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;"><code><span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">services</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">:</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">  neodysk</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">:</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    image</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">: </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">ghcr.io/demianoshb/neodysk-rust:latest</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    container_name</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">: </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">neodysk</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    restart</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">: </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">unless-stopped</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    environment</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">:</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">      PUID</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">: </span><span style="color: rgb(150, 60, 200); --shiki-dark: #E17DD2;">1000</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">      PGID</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">: </span><span style="color: rgb(150, 60, 200); --shiki-dark: #E17DD2;">1000</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">      TZ</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">: </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">Etc/UTC</span><span style="color: rgb(120, 112, 107); --shiki-light-font-style: italic; --shiki-dark: #828282; --shiki-dark-font-style: italic;"> # your time zone, e.g. Europe/Oslo; the maintenance window follows it</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    ports</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">:</span></span>
<span class="line"><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">      - </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">"3000:3000"</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    volumes</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">:</span></span>
<span class="line"><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">      - </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">./config:/config</span></span>
<span class="line"><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">      - </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">/mnt:/mnt:rshared</span></span>
<span class="line"><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">      - </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">/sys/devices/virtual/bdi:/sys/devices/virtual/bdi:rw</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    devices</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">:</span></span>
<span class="line"><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">      - </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">/dev/fuse:/dev/fuse</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    cap_add</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">:</span></span>
<span class="line"><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">      - </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">SYS_ADMIN</span></span>
<span class="line"><span style="color: rgb(250, 80, 15); --shiki-dark: #FA500F;">    security_opt</span><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">:</span></span>
<span class="line"><span style="color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;">      - </span><span style="color: rgb(187, 93, 2); --shiki-dark: #FFAF01;">apparmor:unconfined</span></span></code></pre></div></div></div></div></div></div></div></div></div><p>Available tags: <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">latest</code> (last published <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">v2*</code> tag), <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">v2-beta.NN</code> (pre-releases), <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">rust-dev</code> (manual workflow run on <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">rust</code>). Linux x64 and arm64.</p><div class="relative left-1/2 -translate-x-1/2" style="width: min(100cqw, max(100%, 300px));"><div data-rich-table-inner-html="&lt;table&gt;
  &lt;thead&gt;
    &lt;tr&gt;
      &lt;th&gt;&lt;/th&gt;
      &lt;th&gt;&lt;/th&gt;
    &lt;/tr&gt;
  &lt;/thead&gt;
  &lt;tbody&gt;
    &lt;tr&gt;
      &lt;td&gt;&lt;strong&gt;Port&lt;/strong&gt;&lt;/td&gt;
      &lt;td&gt;&lt;code&gt;3000&lt;/code&gt;, shared by the UI, the SABnzbd API and WebDAV&lt;/td&gt;
    &lt;/tr&gt;
    &lt;tr&gt;
      &lt;td&gt;&lt;strong&gt;Mount&lt;/strong&gt;&lt;/td&gt;
      &lt;td&gt;The library is mounted at &lt;code&gt;/mnt/infinidysk&lt;/code&gt;&lt;/td&gt;
    &lt;/tr&gt;
  &lt;/tbody&gt;
&lt;/table&gt;" data-rich-table-title="" class="w-full pt-3"><div class="rounded-card-md border-default bg-card min-w-full overflow-hidden border dark:bg-transparent"><div class="Vh7FHG_frame"><div class="Vh7FHG_actions" data-rich-table-ui-only=""><button aria-label="Weitere Optionen" id="radix-_r_krv_" aria-haspopup="menu" aria-expanded="false" data-state="closed" data-menu-trigger="" data-popup-trigger="" aria-disabled="false" type="button" class="flex items-center justify-center text-center font-medium cursor-pointer focus-ring relative whitespace-nowrap transition-[background-color,border-color,color,fill,stroke,scale] hover:[transition-duration:0s,0s,0s,0s,0s,75ms] delay-1 hover:delay-0 aria-disabled:cursor-not-allowed aria-busy:cursor-wait aria-busy:text-transparent aria-disabled:aria-busy:text-transparent ease-out duration-75 motion-safe:[&amp;:active:not(:disabled):not([aria-disabled=true]):not([aria-busy=true]):not([data-popup-trigger]):not([data-state=open])]:scale-[97%] [&amp;[data-popup-trigger][data-state=open]]:bg-state-ghost-press bg-state-ghost [&amp;:hover:not([data-popup-trigger][data-state=open]):not(:active):not(:disabled):not([aria-disabled=true]):not([aria-busy=true])]:bg-state-ghost-hover [&amp;:active:not(:disabled):not([aria-disabled=true]):not([aria-busy=true])]:bg-state-ghost-press gap-1 text-sm p-0 rounded-md aria-disabled:text-hint size-7 text-icon-default-subtle"><svg xmlns="http://www.w3.org/2000/svg" width="24px" height="24px" viewBox="0 0 24 24" class="size-[18px]"></svg></button></div><div class="overflow-x-auto">
  |  
-- | --
Port | 3000, shared by the UI, the SABnzbd API and WebDAV
Mount | The library is mounted at /mnt/infinidysk

</div></div></div></div></div><h2>2. First run</h2><p>Open <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">http://&lt;host&gt;:3000</code> and create the admin account, then add your Usenet providers.</p><blockquote><p>[!WARNING]
Do this <strong>before</strong> exposing the port to an untrusted network: until an admin exists, anyone who reaches the page can create one.</p></blockquote><h2>3. Connect your Arr apps</h2><p>Add neodysk in Sonarr/Radarr/… as a <strong>SABnzbd</strong> download client pointing at <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">http://&lt;host&gt;:3000</code> with the API key from the neodysk UI. The category and import path are configured there as usual; neodysk imports the releases as symlinks (Plex and apps on the mount host) or STRM files (Emby, Jellyfin, Kodi).</p><h2>4. Point your media server at the library</h2><ul><li><strong>FUSE mount:</strong> <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">/mnt/infinidysk</code> on the host (requires <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">/dev/fuse</code>, <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">SYS_ADMIN</code>, the <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">rshared</code> mount propagation shown above).</li><li><strong>WebDAV:</strong> <code class="bg-state-ghost-hover rounded-md px-1 py-0.5 font-mono whitespace-normal [overflow-wrap:anywhere] text-sm">http://&lt;host&gt;:3000</code> as a WebDAV share for players on other machines.</li></ul><p>Files are streamed from your providers on first read; playback starts without waiting for a full download.</p><h2>Next steps</h2><ul><li>Providers and priorities: <a href="https://chat.mistral.ai/code/01a21701-49e1-751c-839c-106b0db20a57/Configuration" target="_blank" rel="nofollow noopener noreferrer external" class="wrap-anywhere">Configuration</a> and the upstream <span class="contents" data-state="closed"><a href="https://www.infinidysk.com/v2/install/providers/" target="_blank" rel="nofollow noopener noreferrer external" class="markdown-link" data-state="closed"><span aria-hidden="true" data-exclude-copy="true"><img alt="" loading="lazy" width="16" height="16" decoding="async" data-nimg="1" class="rounded-[25%] object-cover shrink-0 text-informative inline-block! size-4 rounded-[25%]! align-[calc(0.5cap-(--spacing(4))/2)]" style="color: transparent;" src="https://chat.mistral.ai/api/favicon/proxy?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fdomain%3Dwww.infinidysk.com%26sz%3D64"> </span>provider docs</a></span></li><li>Connect Arr apps: upstream <span class="contents" data-state="closed"><a href="https://www.infinidysk.com/v2/install/connect-arr/" target="_blank" rel="nofollow noopener noreferrer external" class="markdown-link" data-state="closed"><span aria-hidden="true" data-exclude-copy="true"><img alt="" loading="lazy" width="16" height="16" decoding="async" data-nimg="1" class="rounded-[25%] object-cover shrink-0 text-informative inline-block! size-4 rounded-[25%]! align-[calc(0.5cap-(--spacing(4))/2)]" style="color: transparent;" src="https://chat.mistral.ai/api/favicon/proxy?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fdomain%3Dwww.infinidysk.com%26sz%3D64"> </span>connect-arr docs</a></span></li><li>All settings: upstream <span class="contents" data-state="closed"><a href="https://www.infinidysk.com/v2/reference/settings/" target="_blank" rel="nofollow noopener noreferrer external" class="markdown-link" data-state="closed"><span aria-hidden="true" data-exclude-copy="true"><img alt="" loading="lazy" width="16" height="16" decoding="async" data-nimg="1" class="rounded-[25%] object-cover shrink-0 text-informative inline-block! size-4 rounded-[25%]! align-[calc(0.5cap-(--spacing(4))/2)]" style="color: transparent;" src="https://chat.mistral.ai/api/favicon/proxy?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fdomain%3Dwww.infinidysk.com%26sz%3D64"> </span>settings reference</a></span> and <a href="https://chat.mistral.ai/code/01a21701-49e1-751c-839c-106b0db20a57/Configuration" target="_blank" rel="nofollow noopener noreferrer external" class="wrap-anywhere">Configuration</a></li><li>Docker details: upstream <span class="contents" data-state="closed"><a href="https://www.infinidysk.com/v2/install/docker/" target="_blank" rel="nofollow noopener noreferrer external" class="markdown-link" data-state="closed"><span aria-hidden="true" data-exclude-copy="true"><img alt="" loading="lazy" width="16" height="16" decoding="async" data-nimg="1" class="rounded-[25%] object-cover shrink-0 text-informative inline-block! size-4 rounded-[25%]! align-[calc(0.5cap-(--spacing(4))/2)]" style="color: transparent;" src="https://chat.mistral.ai/api/favicon/proxy?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fdomain%3Dwww.infinidysk.com%26sz%3D64"> </span>docker install docs</a></span></li></ul><div class="markdown-fenced-code-root"><div data-testid="code-block" data-exclude-copy="true"><div class="border-default relative bg-card text-default rounded-xl border"><div class="overflow-x-auto px-4 [&amp;_pre]:!m-0 [&amp;_pre]:!p-0 [&amp;_pre]:!rounded-none [&amp;_pre]:!border-0 [&amp;_pre]:!bg-transparent [&amp;_*]:![font-size:inherit] dark:[&amp;_.shiki]:![color:var(--shiki-dark)] dark:[&amp;_.shiki_span]:![color:var(--shiki-dark)] pb-4 text-sm !overflow-x-hidden wrap-anywhere [&amp;_code]:![white-space:break-spaces] [&amp;_pre]:![white-space:break-spaces]"><div><pre class="shiki shiki-themes mistral-sunset-light mistral-sunset-dark" style="background-color: rgb(255, 255, 255); --shiki-dark-bg: #222225; color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;"><code><span class="line"><span>*(Hinweis: das yaml-Fence innerhalb des Markdown-Fence oben ist so gewollt — beim Reinkopieren in die Wiki-UI einfach den gesamten Block inklusive der inneren ```yaml-Zeilen kopieren.)*</span></span>
<span class="line"><span></span></span>
<span class="line"><span>---</span></span>
<span class="line"><span></span></span>
<span class="line"><span>### Seitenname: `Configuration`</span></span>
<span class="line"><span></span></span>
<span class="line"><span>```markdown</span></span>
<span class="line"><span># Configuration</span></span>
<span class="line"><span></span></span>
<span class="line"><span>neodysk keeps its state in a config directory (`/config` in the container, mounted from `./config` in the quick start). Back it up before upgrading; moving an install means copying the whole config directory.</span></span>
<span class="line"><span></span></span>
<span class="line"><span>## Environment variables</span></span>
<span class="line"><span></span></span>
<span class="line"><span>The container reads `PUID`, `PGID` and `TZ`. The maintenance window follows `TZ`.</span></span>
<span class="line"><span></span></span>
<span class="line"><span>Application settings can also be set via environment variables with a double-underscore path separator, e.g.:</span></span></code></pre></div></div></div></div></div><p>INFINIDYSK__PROXY__SOCKS5=<span class="[p,div]:whitespace-pre-line wrap-anywhere">socks5h://127.0.0.1:1080</span>
INFINIDYSK__PROXY__SOCKS5_BYPASS=*.local,10.0.0.0/8
INFINIDYSK__PLAY__STREAM_MODE=direct</p><div class="markdown-fenced-code-root"><div data-testid="code-block" data-exclude-copy="true"><div class="border-default relative bg-card text-default rounded-xl border"><div class="overflow-x-auto px-4 [&amp;_pre]:!m-0 [&amp;_pre]:!p-0 [&amp;_pre]:!rounded-none [&amp;_pre]:!border-0 [&amp;_pre]:!bg-transparent [&amp;_*]:![font-size:inherit] dark:[&amp;_.shiki]:![color:var(--shiki-dark)] dark:[&amp;_.shiki_span]:![color:var(--shiki-dark)] pb-4 text-sm !overflow-x-hidden wrap-anywhere [&amp;_code]:![white-space:break-spaces] [&amp;_pre]:![white-space:break-spaces]"><div><pre class="shiki shiki-themes mistral-sunset-light mistral-sunset-dark" style="background-color: rgb(255, 255, 255); --shiki-dark-bg: #222225; color: rgb(36, 32, 29); --shiki-dark: #FFFAEB;"><code><span class="line"><span>Everything configurable in the UI (Settings page) can be mirrored this way; the env var wins over the stored value for the keys it sets.</span></span>
<span class="line"><span></span></span>
<span class="line"><span>## Providers</span></span>
<span class="line"><span></span></span>
<span class="line"><span>Providers are picked from a built-in catalog (`rust/providers/`, one TOML per provider, backbones in `providers/backbones.toml`); hostname, port and backbone come from the picked profile. A custom provider may enter its own hostname/port and pick a backbone, but never invent a new backbone — providers sharing a backbone behave like one group.</span></span>
<span class="line"><span></span></span>
<span class="line"><span>Each provider has:</span></span>
<span class="line"><span></span></span>
<span class="line"><span>- a **priority level** — providers with the same priority form one pool; the next level is tried only after the current level misses (cascade routing is always on, edited with a drag-and-drop priority editor in the UI)</span></span>
<span class="line"><span>- an optional **download speed limit**</span></span>
<span class="line"><span>- optional **per-provider quotas** (hit limits per fixed UTC hour or rolling 24 h)</span></span>
<span class="line"><span></span></span>
<span class="line"><span>## Network / proxy</span></span>
<span class="line"><span></span></span>
<span class="line"><span>An optional process-wide **SOCKS5 outbound proxy** covers NNTP and indexer HTTP traffic, with a bypass list:</span></span>
<span class="line"><span></span></span>
<span class="line"><span>- UI: **Settings → Network** (`proxy.socks5`, `proxy.socks5_bypass`)</span></span>
<span class="line"><span>- env: `INFINIDYSK__PROXY__SOCKS5` / `INFINIDYSK__PROXY__SOCKS5_BYPASS`</span></span>
<span class="line"><span></span></span>
<span class="line"><span>Use `socks5h://` for remote DNS resolution at the proxy. Local/private destinations follow the built-in bypass rules unless you add more.</span></span>
<span class="line"><span></span></span>
<span class="line"><span>## Experiments</span></span>
<span class="line"><span></span></span>
<span class="line"><span>Experimental features are toggled in **Settings → Experiments** and usually need a restart. Currently: **PAR2 repair** (repair-first with provider failover second; see the upstream 2.x docs for the health/PAR2 behavior and [Features](Features) for the fork's read-ahead variant). Saved repair articles live in `repairs/` inside the config folder, capped at 4 GB.</span></span>
<span class="line"><span></span></span>
<span class="line"><span>## Database</span></span>
<span class="line"><span></span></span>
<span class="line"><span>SQLite by default, PostgreSQL supported; the UI can move an existing SQLite install to PostgreSQL. For PostgreSQL, back up with `pg_dump` plus a copy of the config directory (including `repairs/`). Built-in backup/restore supports SQLite only.</span></span>
<span class="line"><span></span></span>
<span class="line"><span>## Reference</span></span>
<span class="line"><span></span></span>
<span class="line"><span>- Upstream settings reference: [infinidysk.com/v2/reference/settings](https://www.infinidysk.com/v2/reference/settings/)</span></span>
<span class="line"><span>- Provider docs: [infinidysk.com/v2/install/providers](https://www.infinidysk.com/v2/install/providers/)</span></span></code></pre></div></div></div></div></div><!--EndFragment-->
</body>
</html>Quick start

A new install of the Rust 2.x line (branch rust). Coming from 1.x? See Upgrade from 1.x instead.
1. Run the container

services:
  neodysk:
    image: ghcr.io/demianoshb/neodysk-rust:latest
    container_name: neodysk
    restart: unless-stopped
    environment:
      PUID: 1000
      PGID: 1000
      TZ: Etc/UTC # your time zone, e.g. Europe/Oslo; the maintenance window follows it
    ports:
      - "3000:3000"
    volumes:
      - ./config:/config
      - /mnt:/mnt:rshared
      - /sys/devices/virtual/bdi:/sys/devices/virtual/bdi:rw
    devices:
      - /dev/fuse:/dev/fuse
    cap_add:
      - SYS_ADMIN
    security_opt:
      - apparmor:unconfined

Available tags: latest (last published v2* tag), v2-beta.NN (pre-releases), rust-dev (manual workflow run on rust). Linux x64 and arm64.
	
Port
	3000, shared by the UI, the SABnzbd API and WebDAV
Mount
	The library is mounted at /mnt/infinidysk
2. First run

Open http://<host>:3000 and create the admin account, then add your Usenet providers.

    [!WARNING]
    Do this before exposing the port to an untrusted network: until an admin exists, anyone who reaches the page can create one.

3. Connect your Arr apps

Add neodysk in Sonarr/Radarr/… as a SABnzbd download client pointing at http://<host>:3000 with the API key from the neodysk UI. The category and import path are configured there as usual; neodysk imports the releases as symlinks (Plex and apps on the mount host) or STRM files (Emby, Jellyfin, Kodi).
4. Point your media server at the library

    FUSE mount: /mnt/infinidysk on the host (requires /dev/fuse, SYS_ADMIN, the rshared mount propagation shown above).
    WebDAV: http://<host>:3000 as a WebDAV share for players on other machines.

Files are streamed from your providers on first read; playback starts without waiting for a full download.
Next steps

    Providers and priorities: [Configuration](https://chat.mistral.ai/code/01a21701-49e1-751c-839c-106b0db20a57/Configuration) and the upstream [ provider docs](https://www.infinidysk.com/v2/install/providers/)
    Connect Arr apps: upstream [ connect-arr docs](https://www.infinidysk.com/v2/install/connect-arr/)
    All settings: upstream [ settings reference](https://www.infinidysk.com/v2/reference/settings/) and [Configuration](https://chat.mistral.ai/code/01a21701-49e1-751c-839c-106b0db20a57/Configuration)
    Docker details: upstream [ docker install docs](https://www.infinidysk.com/v2/install/docker/)

*(Hinweis: das yaml-Fence innerhalb des Markdown-Fence oben ist so gewollt — beim Reinkopieren in die Wiki-UI einfach den gesamten Block inklusive der inneren ```yaml-Zeilen kopieren.)*

---

### Seitenname: `Configuration`

```markdown
# Configuration

neodysk keeps its state in a config directory (`/config` in the container, mounted from `./config` in the quick start). Back it up before upgrading; moving an install means copying the whole config directory.

## Environment variables

The container reads `PUID`, `PGID` and `TZ`. The maintenance window follows `TZ`.

Application settings can also be set via environment variables with a double-underscore path separator, e.g.:

INFINIDYSK__PROXY__SOCKS5=socks5h://127.0.0.1:1080
INFINIDYSK__PROXY__SOCKS5_BYPASS=*.local,10.0.0.0/8
INFINIDYSK__PLAY__STREAM_MODE=direct

Everything configurable in the UI (Settings page) can be mirrored this way; the env var wins over the stored value for the keys it sets.

## Providers

Providers are picked from a built-in catalog (`rust/providers/`, one TOML per provider, backbones in `providers/backbones.toml`); hostname, port and backbone come from the picked profile. A custom provider may enter its own hostname/port and pick a backbone, but never invent a new backbone — providers sharing a backbone behave like one group.

Each provider has:

- a **priority level** — providers with the same priority form one pool; the next level is tried only after the current level misses (cascade routing is always on, edited with a drag-and-drop priority editor in the UI)
- an optional **download speed limit**
- optional **per-provider quotas** (hit limits per fixed UTC hour or rolling 24 h)

## Network / proxy

An optional process-wide **SOCKS5 outbound proxy** covers NNTP and indexer HTTP traffic, with a bypass list:

- UI: **Settings → Network** (`proxy.socks5`, `proxy.socks5_bypass`)
- env: `INFINIDYSK__PROXY__SOCKS5` / `INFINIDYSK__PROXY__SOCKS5_BYPASS`

Use `socks5h://` for remote DNS resolution at the proxy. Local/private destinations follow the built-in bypass rules unless you add more.

## Experiments

Experimental features are toggled in **Settings → Experiments** and usually need a restart. Currently: **PAR2 repair** (repair-first with provider failover second; see the upstream 2.x docs for the health/PAR2 behavior and [Features](Features) for the fork's read-ahead variant). Saved repair articles live in `repairs/` inside the config folder, capped at 4 GB.

## Database

SQLite by default, PostgreSQL supported; the UI can move an existing SQLite install to PostgreSQL. For PostgreSQL, back up with `pg_dump` plus a copy of the config directory (including `repairs/`). Built-in backup/restore supports SQLite only.

## Reference

- Upstream settings reference: [infinidysk.com/v2/reference/settings](https://www.infinidysk.com/v2/reference/settings/)
- Provider docs: [infinidysk.com/v2/install/providers](https://www.infinidysk.com/v2/install/providers/)