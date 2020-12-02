<h1>Medium</h1>

<ol>
	<li>Hosting on Heroku</li>
	<li>New account creation, login, and guest/demo login</li>
	<li>Should have a demo user function</li>
	<li>
		Stories (2 days)
		<ul>
			<li>
				should have:
				<ul>
					<li>id</li>
					<li>user_id</li>
					<li>title</li>
					<li>subtitle</li>
					<li>body</li>
					<li>date</li>
					<li>claps</li>
					<li>comments</li>
				</ul>
			</li>
			<li>
				While posting, should be able to:
				<ul>
					<li>#this is create</li>
					<li>upload image</li>
					<li>search image from database</li>
					<li>add video via video link</li>
					<li>add embed contents</li>
					<li>add separator line</li>
					<li>auto save as draft</li>
					<li>publish</li>
				</ul>
			</li>
			<li>
				After post, story should be able to be:
				<ul>
					<li>update: edited</li>
					<li>delete: deleted</li>
					<li>read1: render on show page</li>
					<li>read2: part of the potential feed</li>
				</ul>
			</li>
			<li>
				While reading, should have functions:
				<ul>
					<li>Dismiss this story</li>
					<li>Mute this author</li>
					<li>Mute this publication</li>
					<li>Report this story</li>
				</ul>
			</li>
		</ul>
	</li>
	<li>
		Commenting on stories (.5 day... hopefully)
		<ul>
			<li>
				Should have:
				<ul>
					<li>author_id</li>
					<li>body</li>
					<li>date</li>
					<li>claps</li>
					<li>tags</li>
					<li>comment</li>
				</ul>
			</li>
		</ul>
	</li>
	<li>
		Follows and feed (1day)
		<ul>
			<li>
				Relationship between author and followers:
				<ul>
					<li>each author should have many followers</li>
					<li>each user should also be able to follow many authors</li>
				</ul>
			</li>
			<li>
				Feed should:
				<ul>
					<li>be rendered on the entry page</li>
					<li>get a collection of stories from followed authors</li>
					<li>
						should also render stories based on:
						<ul>
							<li>reading history</li>
							<li>topics followed</li>
						</ul>
					</li>
					<li>
						Each story on the feed should render:
						<ul>
							<li>author logo</li>
							<li>author</li>
							<li>topic</li>
							<li>title</li>
							<li>date</li>
							<li>read time</li>
						</ul>
					</li>
					<li>
						Each feed should have the drop down functions:
						<ul>
							<li>note: turn it into reusable component.</li>
							<li>Dismiss this story</li>
							<li>Mute this author</li>
							<li>Mute this publication</li>
							<li>Report this story</li>
						</ul>
					</li>
				</ul>
			</li>
		</ul>
	</li>
	<li>
		Likes should: (.5 day again, hopefully)
		<ul>
			<li>belongs to one story, each story should have many likes</li>
			<li>has one liker</li>
			<li>Each author should have many likers based through each stories</li>
		</ul>
	</li>
	<li>Production README</li>
	<li>Bonus: Drafts</li>
	<li>Bonus: Topics/categories</li>
	<li>Bonus: Bookmarks</li>
</ol>
