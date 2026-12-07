# SAM demo company: Larkfield Group

The one fictional organization behind every demo in the SAM family: SAM Runway, SAM Daybook, SAM Ask, SAM Seat Calculator and the landing page. Everything in `company.json` is invented. Any resemblance to a real company, product or person is unintended.

`company.json` here is the master. SAM Runway keeps a byte-identical copy in `tools/demo/company.json`, and SAM Daybook keeps one in `scripts/demo/company.json`. Each repo has a test that fails if its copy drifts from the others. To change the company, edit this file and copy it to both repos in the same change.

## License

MIT, copyright Connor Fray. See [LICENSE](LICENSE).
