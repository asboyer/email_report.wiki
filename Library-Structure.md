## What is the end user experience?

* end user has some code that makes some figures
* end user puts these figures (or dataframes) into a list

`import email_project as email`

`# end user supplies this code`
`figure_list = [fig1, fig2, df1, fig3]`
`title_list = ['title1', 'title2', 'title3', 'title'4]
`caption_list = ['caption1', 'caption2', 'caption3', 'caption4']

`username = get_username()`
`pwd = get_pwd`

`# this is what our library does`
`mailer = email.setup(sender_email, pwd, recipient_list, template='green_theme', embed=True)`
`mailer.generate_report(figure_list, title_list, caption_list, report_name='final.html')`
`mailer.send_email(email_subject, email_text, schedule=None)`



## How is the library organized?

email_report/

-- setup.py

-- README.md

-- email_report.py

-- templates/

-- -- green_theme.html

-- -- red_theme.html

-- -- red_stripes.html

-- docs/

-- -- examples.py

-- -- example_html.py


-- tests/

-- -- test_email_report.py




