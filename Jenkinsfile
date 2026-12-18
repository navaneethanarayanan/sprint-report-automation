
#!/bin/bash

# ==========================================================
# JIRA SPRINT REPORT AUTOMATION
# IITM PRAVARTAK - Reconstructed Version
# ==========================================================

set -euo pipefail

# ---------------- CONFIGURATION ----------------

JIRA_URL="${JIRA_URL:-https://bdb-project.atlassian.net}"
JIRA_EMAIL="${JIRA_EMAIL:?Set JIRA_EMAIL}"
JIRA_API_TOKEN="${JIRA_API_TOKEN:?Set JIRA_API_TOKEN}"

PROJECT_KEY="${PROJECT_KEY:-BP}"
BOARD_ID="${BOARD_ID:-15}"

TEAM_UUID="${TEAM_UUID:-986ee46e-795d-42ff-8ff7-8eb1a1a27b58}"

SPRINT_FIELD="customfield_10020"
TEAM_FIELD="customfield_10001"

REPORT_DIR="${REPORT_DIR:-reports}"
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")

CSV_FILE="$REPORT_DIR/sprint_report_$TIMESTAMP.csv"
SUMMARY_FILE="$REPORT_DIR/sprint_summary_$TIMESTAMP.txt"

mkdir -p "$REPORT_DIR"

# ---------------- DEPENDENCY CHECK ----------------

for cmd in curl jq; do
    if ! command -v "$cmd" >/dev/null 2>&1; then
        echo "ERROR: $cmd is not installed"
        exit 1
    fi
done

# ---------------- JIRA API FUNCTION ----------------

jira_get() {
    local endpoint="$1"

    curl -fsS \
        --user "$JIRA_EMAIL:$JIRA_API_TOKEN" \
        --header "Accept: application/json" \
        "$JIRA_URL$endpoint"
}

# ---------------- GET ACTIVE SPRINT ----------------

echo "Fetching active sprint..."

SPRINT_RESPONSE=$(jira_get \
    "/rest/agile/1.0/board/$BOARD_ID/sprint?state=active")

SPRINT_ID=$(echo "$SPRINT_RESPONSE" | jq -r \
    '.values[0].id // empty')

SPRINT_NAME=$(echo "$SPRINT_RESPONSE" | jq -r \
    '.values[0].name // empty')

if [[ -z "$SPRINT_ID" ]]; then
    echo "ERROR: No active sprint found"
    exit 1
fi

echo "Active Sprint: $SPRINT_NAME"
echo "Sprint ID: $SPRINT_ID"

# ---------------- BUILD JQL ----------------

JQL="project = $PROJECT_KEY AND sprint = $SPRINT_ID AND cf[10001] = \"$TEAM_UUID\" AND issuetype in (Story, Bug, Task, Sub-task)"

# ---------------- CSV HEADER ----------------

echo '"Issue Key","Issue Type","Summary","Status","Assignee","Created","Updated","Sprint","Team","Comments"' > "$CSV_FILE"

# ---------------- INITIALIZE COUNTERS ----------------

TOTAL=0
DONE=0
IN_PROGRESS=0
OPEN=0

BUGS=0
STORIES=0
TASKS=0
SUBTASKS=0

PAGE_TOKEN=""
PAGE=1

# ---------------- FETCH ISSUES ----------------

while true; do

    echo "Fetching issue page: $PAGE"

    if [[ -z "$PAGE_TOKEN" ]]; then
        RESPONSE=$(curl -fsSG \
            --user "$JIRA_EMAIL:$JIRA_API_TOKEN" \
            --header "Accept: application/json" \
            --data-urlencode "jql=$JQL" \
            --data-urlencode "maxResults=100" \
            --data-urlencode "fields=summary,status,issuetype,assignee,created,updated,$SPRINT_FIELD,$TEAM_FIELD" \
            "$JIRA_URL/rest/api/3/search/jql")
    else
        RESPONSE=$(curl -fsSG \
            --user "$JIRA_EMAIL:$JIRA_API_TOKEN" \
            --header "Accept: application/json" \
            --data-urlencode "jql=$JQL" \
            --data-urlencode "maxResults=100" \
            --data-urlencode "nextPageToken=$PAGE_TOKEN" \
            --data-urlencode "fields=summary,status,issuetype,assignee,created,updated,$SPRINT_FIELD,$TEAM_FIELD" \
            "$JIRA_URL/rest/api/3/search/jql")
    fi

    ISSUE_COUNT=$(echo "$RESPONSE" | jq '.issues | length')

    if [[ "$ISSUE_COUNT" -eq 0 ]]; then
        break
    fi

    while IFS= read -r ISSUE; do

        KEY=$(echo "$ISSUE" | jq -r '.key')
        TYPE=$(echo "$ISSUE" | jq -r '.fields.issuetype.name // "Unknown"')
        SUMMARY=$(echo "$ISSUE" | jq -r '.fields.summary // ""')
        STATUS=$(echo "$ISSUE" | jq -r '.fields.status.name // "Unknown"')

        ASSIGNEE=$(echo "$ISSUE" | jq -r \
            '.fields.assignee.displayName // "Unassigned"')

        CREATED=$(echo "$ISSUE" | jq -r '.fields.created // ""')
        UPDATED=$(echo "$ISSUE" | jq -r '.fields.updated // ""')

        SPRINT=$(echo "$ISSUE" | jq -r \
            --argjson sid "$SPRINT_ID" \
            '[.fields.customfield_10020[]? |
            select(.id == $sid) | .name][0] // ""')

        TEAM=$(echo "$ISSUE" | jq -r \
            '.fields.customfield_10001.name // "Unknown"')

        # -------- STATUS COUNTS --------

        case "$STATUS" in
            Done|Closed|Resolved)
                ((DONE+=1))
                ;;
            "In Progress"|"In Review")
                ((IN_PROGRESS+=1))
                ;;
            *)
                ((OPEN+=1))
                ;;
        esac

        # -------- ISSUE TYPE COUNTS --------

        case "$TYPE" in
            Bug) ((BUGS+=1)) ;;
            Story) ((STORIES+=1)) ;;
            Task) ((TASKS+=1)) ;;
            "Sub-task"|"Subtask") ((SUBTASKS+=1)) ;;
        esac

        ((TOTAL+=1))

        # -------- FETCH COMMENTS --------

        COMMENT_RESPONSE=$(jira_get \
            "/rest/api/3/issue/$KEY/comment?maxResults=1000")

        COMMENTS=$(echo "$COMMENT_RESPONSE" | jq -r '
            [.comments[]? |
            ((.author.displayName // "Unknown") + ": " +
            ([.body.content[]?.content[]?.text // empty] | join(" ")))]
            | join(" || ")
        ')

        # -------- CSV OUTPUT --------

        jq -nr \
            --arg key "$KEY" \
            --arg type "$TYPE" \
            --arg summary "$SUMMARY" \
            --arg status "$STATUS" \
            --arg assignee "$ASSIGNEE" \
            --arg created "$CREATED" \
            --arg updated "$UPDATED" \
            --arg sprint "$SPRINT" \
            --arg team "$TEAM" \
            --arg comments "$COMMENTS" \
            '[$key,$type,$summary,$status,$assignee,
              $created,$updated,$sprint,$team,$comments] | @csv' \
            >> "$CSV_FILE"

    done < <(echo "$RESPONSE" | jq -c '.issues[]')

    PAGE_TOKEN=$(echo "$RESPONSE" | jq -r \
        '.nextPageToken // empty')

    [[ -z "$PAGE_TOKEN" ]] && break

    ((PAGE+=1))

done

# ---------------- COMPLETION RATE ----------------

if [[ "$TOTAL" -gt 0 ]]; then
    COMPLETION=$((DONE * 100 / TOTAL))
else
    COMPLETION=0
fi

# ---------------- GENERATE SUMMARY ----------------

{
    echo "========================================"
    echo "       SPRINT AUTOMATION REPORT"
    echo "========================================"
    echo
    echo "Project       : $PROJECT_KEY"
    echo "Sprint        : $SPRINT_NAME"
    echo "Sprint ID     : $SPRINT_ID"
    echo "Team UUID     : $TEAM_UUID"
    echo "Generated     : $(date)"
    echo
    echo "----------- ISSUE SUMMARY --------------"
    echo "Total Issues  : $TOTAL"
    echo "Done          : $DONE"
    echo "In Progress   : $IN_PROGRESS"
    echo "Open          : $OPEN"
    echo
    echo "----------- ISSUE TYPES ----------------"
    echo "Stories       : $STORIES"
    echo "Bugs          : $BUGS"
    echo "Tasks         : $TASKS"
    echo "Sub-tasks     : $SUBTASKS"
    echo
    echo "----------- COMPLETION ----------------"
    echo "Completion    : $COMPLETION%"
    echo
    echo "CSV Report    : $CSV_FILE"
    echo "========================================"
} | tee "$SUMMARY_FILE"

echo
echo "Sprint report generated successfully!"

