<script lang="ts">
	import Hero from '$lib/components/Hero.svelte';
	import ProjectSection from '$lib/components/ProjectSection.svelte';

	const siteUrl = 'https://robbyambler.github.io/';
	const title = 'Against All Odds: Robby Ambler, Technology Meets Mission';
	const description =
		'Robby Ambler builds tools and technology for missionaries, from Oikos Map to Reach RVA and the North American Bengali Network. Based in Henrico, Virginia.';

	// Structured data for search engines. "<" is escaped so the JSON can never close the script tag early.
	const jsonLd = JSON.stringify([
		{
			'@context': 'https://schema.org',
			'@type': 'Person',
			name: 'Robby Ambler',
			url: siteUrl,
			sameAs: ['https://github.com/robbyambler']
		},
		{
			'@context': 'https://schema.org',
			'@type': 'WebSite',
			name: 'Against All Odds',
			url: siteUrl,
			author: { '@type': 'Person', name: 'Robby Ambler' }
		}
	]).replace(/</g, '\\u003c');
</script>

<svelte:head>
	<title>{title}</title>
	<meta name="description" content={description} />
	<meta name="author" content="Robby Ambler" />
	<link rel="canonical" href={siteUrl} />

	<meta property="og:type" content="website" />
	<meta property="og:site_name" content="Against All Odds" />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={description} />
	<meta property="og:url" content={siteUrl} />
	<meta name="twitter:card" content="summary" />
	<meta name="twitter:title" content={title} />
	<meta name="twitter:description" content={description} />

	{@html `<script type="application/ld+json">${jsonLd}</script>`}
</svelte:head>

<Hero />

<ProjectSection
	id="oikos"
	num="01"
	eyebrow="Web App"
	title="Oikos Map"
	description="Map the people in your household of influence: who you're praying for, sharing the gospel with, and equipping to do the same. Squares are believers, circles are not yet. Everything stays in your own browser."
	cta="Build your map"
	href="https://robbyambler.github.io/oikos-map/"
	repoHref="https://github.com/robbyambler/oikos-map/"
	accent="#10b981"
	bg="#ecfdf5"
/>

<ProjectSection
	id="phases"
	num="02"
	eyebrow="MCP Server"
	title="Phases of Engagement"
	description="A structured framework for understanding the arc of missionary work — from first contact to sustainable partnership."
	cta="Explore the tool"
	href="#"
	accent="#0ea5e9"
	bg="#f0f9ff"
	flip={true}
/>

<ProjectSection
	id="mdcu"
	num="03"
	eyebrow="Fan Theory"
	title="Matt Damon Cinematic Universe"
	description="A tongue-in-cheek but internally consistent theory: every Matt Damon character is the same person. One arc, eighteen aliases, and a friend from South Boston who knew him before any of it started."
	cta="Enter the MDCU"
	href="https://robbyambler.github.io/MDCU/mdcu.html"
	repoHref="https://github.com/robbyambler/MDCU/"
	accent="#8b5cf6"
	bg="#f5f3ff"
/>

<ProjectSection
	id="nab"
	num="04"
	eyebrow="Network"
	title="North American Bengali Network"
	description="Uniting practitioners across North America who are committed to reaching Bengali communities with the gospel."
	cta="Visit the network"
	href="https://nabnetwork.org"
	accent="#f59e0b"
	bg="#fffbeb"
	flip={true}
/>

<ProjectSection
	id="reachrva"
	num="05"
	eyebrow="Gospel Advance Strategy"
	title="Reach RVA"
	description="A comprehensive gospel advance and church planting strategy for the Richmond, VA metro area. No place left without a gospel witness."
	cta="Explore the strategy"
	href="https://reachrva.com"
	accent="#e11d48"
	bg="#fff1f2"
/>

<ProjectSection
	id="dhaka"
	num="06"
	eyebrow="Arcade Game"
	title="Dhaka Dash"
	description="Ever tried to cross the road in Dhaka? Now you can, without the bruises. Help Rupa dodge buses, rickshaws and river launches across ten streets, with one life bar and a bus that is definitely coming the wrong way. Plays in English and Bengali."
	cta="Play Dhaka Dash"
	href="https://robbyambler.github.io/dhaka-dash/"
	repoHref="https://github.com/robbyambler/dhaka-dash"
	accent="#ea580c"
	bg="#fff7ed"
	flip={true}
/>

<ProjectSection
	id="stones"
	num="07"
	eyebrow="Party Game"
	title="Twelve Stones"
	description="Bible trivia around a board, played on everyone's phones at once. Roll, pick a direction, and answer for the category you land on. Miss one and the fastest friend at the table steals your stone. No app, no accounts, just a four-letter code."
	cta="Play Twelve Stones"
	href="https://robbyambler.github.io/twelve-stones/"
	repoHref="https://github.com/robbyambler/twelve-stones"
	accent="#22318c"
	bg="#eef1f7"
/>
